<div align="center">

# 🔌 EDI 837 / 835 Validator

**Parse and sanity-check healthcare EDI before it costs you a denial**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![EDI](https://img.shields.io/badge/X12_EDI-0E7C7B?style=for-the-badge) ![837](https://img.shields.io/badge/837_Claims-2C5364?style=for-the-badge) ![835](https://img.shields.io/badge/835_Remittance-E4405F?style=for-the-badge)

</div>

## 🎯 Purpose
A dependency-free Python parser/validator for X12 837 (claims) and 835 (remittance) files: segment inventory, envelope checks (ISA/GS/ST/SE counts), claim totals vs service lines, and CARC/RARC extraction from CAS segments.

## 🐍 Core parser
```python
def parse_edi(text):
    segments = [s.strip().split("*") for s in text.replace("\n","").split("~") if s.strip()]
    return segments

def validate(segments):
    ids = [s[0] for s in segments]
    errors = []
    for required in ("ISA","GS","ST","SE","GE","IEA"):
        if required not in ids: errors.append(f"Missing {required}")
    st = next((s for s in segments if s[0]=="ST"), None)
    se = next((s for s in segments if s[0]=="SE"), None)
    if st and se and int(se[1]) != len(segments[ids.index("ST"):ids.index("SE")+1]):
        errors.append("SE segment count mismatch")
    return errors

def denial_codes(segments):
    return [(s[1], s[2]) for s in segments if s[0]=="CAS"]  # group, CARC
```

## ✅ Checks included
- Envelope integrity: ISA/IEA, GS/GE, ST/SE pairing & counts
- 837: CLM total vs sum of SV1/SV2 line charges
- 835: CLP status, CAS adjustment groups (CO/PR/OA), BPR payment total
- Missing required segments per transaction type

> Test with synthetic EDI only. Never commit real claim files — they contain PHI.

---
*By [Solomon Das](https://github.com/dassolomon4896) · [Portfolio](https://solomondas.pages.dev)*
