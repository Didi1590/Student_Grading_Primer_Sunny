# Edge Case: Students with missing marks in /stats

## 1) The edge case identified

Some students may not have a mark (mark = null).  
The specification does not clearly define how these students should be handled when calculating statistics in the `/stats` endpoint.

If we include null marks in calculations, it may cause errors or incorrect statistics.

---

## 2) How it is handled in the implementation

In the `/stats` implementation:

- Students with `mark = null` are ignored when calculating statistics.
- Only valid integer marks are included.
- If there are no valid marks at all, the endpoint returns:
{
"count": 0,
"average": null,
"min": null,
"max": null
}

This ensures:
- No division-by-zero errors
- No incorrect averages
- The statistics accurately reflect only valid student marks