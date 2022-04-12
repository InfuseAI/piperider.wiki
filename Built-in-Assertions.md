# Column

These are built-in assertions that you can use to test against column values.

## shouldExist

The specified column should exists.

Example:
```yaml
- function: shouldExist
  column:
    - o_totalprice
```

## shouldBeUnique

The specified column values should be unique.

Example:
```yaml
- function: shouldBeUnique
  column:
    - o_totalprice
```

## shouldBeNull

The specified column values should be null.

Example:
```yaml
- function: shouldBeNull
  column:
    - o_totalprice
```

## shouldNotBeNull

The specified column values should not be null.

Example:
```yaml
- function: shouldNotBeNull
  column:
    - o_totalprice
```

## shouldBeInSet

The specified column values should be in set.

Example:
```yaml
- function: shouldBeInSet
  column:
    - o_totalprice
  params: [1, 2, 3]
```

## shouldNotBeInSet

The specified column values should be in set.

Example:
```yaml
- function: shouldNotBeInSet
  column:
    - o_totalprice
  params: [1, 2, 3]
```

## shouldDistinctBeInSet

The specified column distinct values should be in set.

Example:
```yaml
- function: shouldDistinctBeInSet
  column:
    - o_totalprice
  params: [1, 2, 3]
```

## shouldDistinctContainSet

The specified column distinct values should contain the set.

Example:
```yaml
- function: shouldDistinctContainSet
  column:
    - o_totalprice
  params: [1, 2, 3]
```

## shouldDistinctEqualSet

The specified column distinct values should equal the set.

Example:
```yaml
- function: shouldDistinctEqualSet
  column:
    - o_totalprice
  params: [1, 2, 3]
```

## shouldBeType
## shouldBeInTypes
## shouldBeInRange
## shouldMaxBeInRange
## shouldMinBeInRange
## shouldMeanBeInRange
## shouldMedianBeInRange
## shouldSumBeInRange
## shouldStdevBeInRange
## shouldLengthBeInRange
## shouldBeJSONParseable
## shouldBeDateParseable
## shouldMatchRegex
## shouldNotMatchRegex
## shouldMatchRegexList
## shouldNotMatchRegexList

# Table

These are built-in assertions that you can use to test against table columns or rows.

## tableRowCountEqual
## tableRowCountInRange
## tableColumnCountEqual
## tableColumnCountInRange
## tableColumnMatchList
## tableColumnMatchSet