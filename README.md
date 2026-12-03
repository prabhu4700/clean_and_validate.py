# clean_and_validate.py
This Python code cleans messy order data. It removes duplicate rows, fixes dates and money formats, handles missing values, and checks for wrong inputs like bad PIN codes. Good rows go to a clean file, and bad or incomplete rows go to a separate check file. It keeps data safe and easy to use for analysis.
import re
from datetime import datetime
from typing import Any
import pandas as pd


ALLOWED_STATUSES = {"PAID", "PENDING", "CANCELLED", "REFUNDED"}
PIN_REGEX = re.compile(r"^[1-9][0-9]{5}$")
DATE_FORMATS = ("%Y-%m-%d", "%Y/%m/%d", "%d/%m/%Y")


def parse_order_date(val: Any) -> str | None:
    """Parse supported date formats into ISO-8601 (YYYY-MM-DD)."""
    if val is None or (isinstance(val, float) and pd.isna(val)):
        return None
    text = str(val).strip()
    if not text:
        return None
    for fmt in DATE_FORMATS:
        try:
            return datetime.strptime(text, fmt).strftime("%Y-%m-%d")
        except ValueError:
            continue
    return None


def parse_amount_inr(val: Any) -> float | None:
    """Extract numeric INR amount from formatted strings; reject placeholders/negatives."""
    if val is None or (isinstance(val, float) and pd.isna(val)):
        return None
    text = str(val).strip()
    if not text or text.upper() in {"N/A", "NA", "NULL", "NONE", "-"}:
        return None
    cleaned = re.sub(r"[₹,\s]", "", text)
    cleaned = re.sub(r"\bINR\b", "", cleaned, flags=re.IGNORECASE).strip()
    try:
        amount = float(cleaned)
    except ValueError:
        return None
    if amount < 0:
        return None
    return round(amount, 2)


def normalize_status(val: Any) -> str | None:
    """Normalize order status to uppercase canonical enum value."""
    if val is None or (isinstance(val, float) and pd.isna(val)):
        return None
    norm = str(val).strip().upper()
    return norm if norm in ALLOWED_STATUSES else None


def validate_pin(val: Any) -> str | None:
    """Validate 6-digit Indian PIN code (cannot start with 0)."""
    if val is None or (isinstance(val, float) and pd.isna(val)):
        return None
    digits_only = re.sub(r"\s+", "", str(val).strip())
    return digits_only if PIN_REGEX.match(digits_only) else None


def clean_and_validate_orders(raw_df: pd.DataFrame) -> tuple[pd.DataFrame, pd.DataFrame]:
    """
    Deduplicate, standardize, and structurally validate order records.
    Returns (valid_df, quarantine_df).
    """
    df = raw_df.copy()

    # 1. Standardize raw text fields before deduplication
    df["id"] = df["id"].astype(str).str.strip().str.upper()
    df["customer_name"] = (
        df["customer"].astype(str).str.strip().str.replace(r"\s+", " ", regex=True).str.title()
    )
    df["order_date"] = df["date"].apply(parse_order_date)
    df["amount_inr"] = df["total"].apply(parse_amount_inr)
    df["amount_missing"] = df["amount_inr"].isna()
    df["currency"] = df["amount_inr"].apply(lambda x: "INR" if pd.notna(x) else None)
    df["order_status"] = df["status"].apply(normalize_status)
    df["postal_code"] = df["pin"].apply(validate_pin)

    # 2. Deduplicate by canonical order ID (keep most complete record first)
    df["_completeness"] = df[["order_date", "amount_inr", "order_status", "postal_code"]].notna().sum(axis=1)
    df = df.sort_values(by=["id", "_completeness"], ascending=[True, False])
    deduped = df.drop_duplicates(subset=["id"], keep="first").drop(columns=["_completeness"])

    # 3. Structural validation checks
    valid_rows = []
    quarantine_rows = []

    for _, row in deduped.iterrows():
        errors = []
        if not row["id"]:
            errors.append("missing_order_id")
        if not row["customer_name"]:
            errors.append("missing_customer_name")
        if row["order_date"] is None:
            errors.append("invalid_or_missing_date")
        if row["amount_inr"] is None:
            errors.append("invalid_or_missing_amount")
        if row["order_status"] is None:
            errors.append("invalid_or_missing_status")
        if row["postal_code"] is None:
            errors.append("invalid_pin_format")

        record = {
            "order_id": row["id"],
            "customer_name": row["customer_name"],
            "order_date": row["order_date"],
            "amount_inr": row["amount_inr"],
            "currency": row["currency"],
            "order_status": row["order_status"],
            "postal_code": row["postal_code"],
            "amount_missing": bool(row["amount_missing"]),
        }

        if errors:
            record["quarantine_reasons"] = ";".join(errors)
            quarantine_rows.append(record)
        else:
            valid_rows.append(record)

    valid_df = pd.DataFrame(valid_rows)
    quarantine_df = pd.DataFrame(quarantine_rows)
    return valid_df, quarantine_df


if __name__ == "__main__":
    sample_data = [
        {
            "id": "ORD-101",
            "customer": "Ananya Sharma ",
            "date": "03/12/2026",
            "total": "₹1,450.00",
            "status": "paid",
            "pin": "641001",
        },
        {
            "id": "ORD-101",
            "customer": "ananya sharma",
            "date": "2026-12-03",
            "total": "1450",
            "status": "PAID",
            "pin": "641001",
        },
        {
            "id": "ORD-102",
            "customer": "Karthik M",
            "date": "2026/12/03",
            "total": "N/A",
            "status": "pending",
            "pin": "64100",
        },
    ]

    raw_orders = pd.DataFrame(sample_data)
    clean_orders, quarantined_orders = clean_and_validate_orders(raw_orders)

    print("=== VALIDATED ORDERS ===")
    print(clean_orders.to_string(index=False))
    print("\n=== QUARANTINED ORDERS ===")
    print(quarantined_orders.to_string(index=False))

    clean_orders.to_csv("validated_orders.csv", index=False)
    quarantined_orders.to_csv("quarantined_orders.csv", index=False)
