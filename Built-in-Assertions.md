# Column

These are built-in assertions that you can use to test against column values.

## shouldExist

The specified column should exists.

Example:
```
- function: shouldExist
  column:
    - o_totalprice
```

## shouldBeUnique
## shouldBeNull
## shouldNotBeNull
## shouldBeInSet
## shouldNotBeInSet
## shouldDistinctBeInSet
## shouldDistinctContainSet
## shouldDistinctEqualSet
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