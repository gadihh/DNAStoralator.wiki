# Error-Prone Patterns (Motifs) & GC Content-Based Error Adjustment

DNA-Storalator now supports advanced error customization based on user-defined sequence patterns and GC content thresholds. This optional feature enables simulation of more realistic error profiles by capturing known biases in synthesis and sequencing processes.

## How It Works

You can provide a `.json` file that includes:

- **Error-prone motifs**: short DNA sequences (also called *shortmers*) with associated error rate increases.
- **GC content thresholds**: upper and lower bounds for GC content, along with a specified error rate increase if the bounds are exceeded.

During simulation:

- The tool scans each design strand for any listed motifs and increases the error rate for matching strands.
- It also calculates the GC content of each strand and applies a global error rate increase if it falls below `GC_min` or above `GC_max`.

## Example `errorpatterns.json` (can be found in the input directory)

```json
{
  "ATCATACTGCGCACGTAGACAC": 0.05,
  "TGTGCTGC": 0.2,
  "CACGAGATCTCAG": 0.22,
  "TCTGAGTCGTCGTGTGTCTAGTGT": 0.25,
  "GC_min": 0.3,
  "GC_max": 0.7,
  "GC_increase": 0.5
}
```

## What This Means
- Any strand containing "TGTGCTGC" will have its error rate increased by 20%.

- Any strand with GC content below 0.3 or above 0.7 will have its error rate increased by 50%.

- These effects are cumulative, so a strand with both a matching motif and out-of-bounds GC content will receive both increases.

If no JSON is provided, the default behavior increases error rates by 50% for strands with GC content < 0.3 or > 0.7.

Note: This feature is optional and backward-compatible.