# Auto-Prediction System Prompt

## Overview
Implement an intelligent autocomplete/auto-prediction system that combines three core matching strategies to provide accurate, typo-tolerant suggestions ranked by relevance and frequency.

---

## Core Components

### 1. Trie-Based Prefix Matching
**Purpose:** Fast, exact prefix-based suggestion retrieval

**Requirements:**
- Build a Trie (prefix tree) data structure from all candidate strings
- Support insertion of new items with O(m) complexity where m = string length
- Retrieve all strings matching a given prefix in O(m + k) where k = number of matches
- Handle case-insensitive matching (normalize input to lowercase for comparison)
- Return all complete words that start with the given prefix

**Expected Behavior:**
```
Input: "app"
Trie Contains: ["apple", "application", "apply", "append", "app"]
Output: ["apple", "application", "apply", "append", "app"]
```

---

### 2. Fuzzy Matching (Typo Tolerance)
**Purpose:** Handle misspellings and character transpositions

**Requirements:**
- Implement Levenshtein Distance or similar edit distance algorithm
- Support threshold-based filtering (default: max edit distance ≤ 2)
- Calculate distance between user input and candidate strings
- Only return candidates within the acceptable distance threshold
- Edit operations include: insertions, deletions, substitutions, transpositions

**Expected Behavior:**
```
Input: "aple" (typo)
Candidates: ["apple", "ample", "apply", "maple"]
Max Distance: 2
Output: ["apple"(1), "ample"(1), "apply"(2), "maple"(2)]
```

**Allowed Edits:**
- Insert a character: "apl" → "appl"
- Delete a character: "appple" → "apple"
- Replace a character: "appl" → "apple"
- Transpose characters: "aplpe" → "apple"

---

### 3. Frequency-Based Ranking
**Purpose:** Prioritize suggestions based on usage patterns

**Requirements:**
- Track frequency/popularity score for each candidate
- Higher frequency items appear first in results
- Frequency scores should decay over time (optional: implement time-weighted scoring)
- When multiple items have similar match quality, frequency acts as the tie-breaker
- Initial frequency can be based on: user count, request count, or explicit weights

**Scoring Logic:**
```
Final Score = (Match Quality * 0.6) + (Normalized Frequency * 0.4)

Match Quality:
  - Exact Prefix Match: 1.0
  - Fuzzy Match at distance 1: 0.8
  - Fuzzy Match at distance 2: 0.6

Normalized Frequency: (Item Frequency / Max Frequency in Dataset)
```

---

## Integration Interface

### Input
```
{
  "query": string,           // User input (e.g., "apl")
  "max_results": number,     // Limit results (default: 10)
  "fuzzy_threshold": number  // Max edit distance (default: 2)
}
```

### Output
```
{
  "suggestions": [
    {
      "text": string,           // The suggested item
      "score": number,          // Combined relevance score (0-1)
      "match_type": string,     // "prefix" | "fuzzy"
      "edit_distance": number,  // Levenshtein distance (0 for prefix)
      "frequency": number       // Popularity/usage count
    }
  ],
  "query_time_ms": number    // Performance metric
}
```

---

## Implementation Checklist

- [ ] Trie data structure with insert/search methods
- [ ] Levenshtein distance calculator with memoization
- [ ] Frequency tracking system
- [ ] Query parser (handle spaces, special characters)
- [ ] Result ranking and scoring algorithm
- [ ] Deduplication (avoid duplicate suggestions)
- [ ] Performance optimization (limit Trie traversal, cache results)
- [ ] Edge case handling:
  - Empty query → return top N by frequency
  - Query longer than any candidate → no prefix matches
  - Multiple exact matches → rank by frequency
  - No results → return nearest fuzzy matches

---

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Empty query `""` | Return top suggestions by frequency |
| Single character `"a"` | Return all items starting with 'a' |
| Query longer than all items | Return fuzzy matches only |
| Special characters in query | Normalize or skip; alert if needed |
| Duplicate candidates | Return only unique results |
| Frequency = 0 for all | Sort by match quality alone |
| Case sensitivity | Default to case-insensitive matching |

---

## Performance Targets

- **Trie Build Time:** O(n*m) where n = total items, m = avg length
- **Query Response:** < 10ms for typical queries
- **Memory:** Efficient Trie compression for large datasets
- **Fuzzy Matching:** Optimize with early termination and pruning

---

## Example Data & Expected Results

**Dataset:**
```
Items with Frequency:
- "apple" (100)
- "application" (95)
- "apply" (80)
- "append" (60)
- "ample" (40)
```

**Query: "app"**
```
Results (Prefix Match):
1. "apple" (score: 0.97)
2. "application" (score: 0.95)
3. "apply" (score: 0.92)
4. "append" (score: 0.88)
```

**Query: "apl"** (typo)
```
Results (Fuzzy Match):
1. "apple" (score: 0.84, distance: 1)
2. "apply" (score: 0.76, distance: 1)
3. "ample" (score: 0.65, distance: 2)
```

---

## Optional Enhancements

1. **Context-Aware Ranking:** Weight recent searches higher
2. **Personalization:** Track per-user frequency separately
3. **Multi-Language Support:** Handle accents and diacritics
4. **Trie Compression:** Use Patricia Trie for memory efficiency
5. **Caching:** Store frequent queries' results
6. **Analytics:** Log queries and selections for training

---

## Integration Steps

1. **Initialize:** Load data into Trie, set up frequency tracker
2. **Index:** Build Trie structure for all candidate items
3. **Query Processing:**
   - Normalize input (lowercase, trim whitespace)
   - Extract prefix matches from Trie
   - Calculate fuzzy matches for non-matches
   - Combine and rank results by score
   - Return top N results within response time
4. **Track Usage:** Update frequency scores on selection
5. **Monitor:** Log query time and result quality metrics

---

## Testing Scenarios

- ✓ Exact prefix match
- ✓ Typo with 1 edit distance
- ✓ Typo with 2 edit distances
- ✓ No matches found
- ✓ Empty input
- ✓ Case-insensitive matching
- ✓ Special characters handling
- ✓ Performance under load (1000+ items)
- ✓ Frequency sorting correctness
