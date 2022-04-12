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

The specified column values should be the provided data type.

The `params` field is a string representing the data type. The valid types are determined by the current backend implementation. For example, valid types for
PandasDataset include any numpy dtype values (such as 'int64') or native python types (such as 'int'),
whereas valid types for a SqlAlchemyDataset include types named by the current driver such as 'INTEGER'
in most SQL dialects and 'TEXT' in dialects such as postgresql. Valid types for SparkDFDataset include
'StringType', 'BooleanType' and other pyspark-defined type names. 

Example:
```yaml
- function: shouldBeType
  column:
    - o_totalprice
  params: int
```

## shouldBeInTypes

The specified column values should be in the provided data type list.

The `params` field is a string representing the data type. The valid types are determined by the current backend implementation. For example, valid types for
PandasDataset include any numpy dtype values (such as 'int64') or native python types (such as 'int'),
whereas valid types for a SqlAlchemyDataset include types named by the current driver such as 'INTEGER'
in most SQL dialects and 'TEXT' in dialects such as postgresql. Valid types for SparkDFDataset include
'StringType', 'BooleanType' and other pyspark-defined type names. 

Example:
```yaml
- function: shouldBeInTypes
  column:
    - o_totalprice
  params: [ int, string ]
```

## shouldBeInRange

The specified column values should be in the provided range.

Example:
```yaml
- function: shouldBeInRange
  column:
    - o_totalprice
  params: [100, 10000] # [min, max]
```

## shouldMaxBeInRange

The specified column max value should be in the provided range.

Example:
```yaml
- function: shouldMaxBeInRange
  column:
    - o_totalprice
  params: [100, 10000] # [min, max]
```

## shouldMinBeInRange

The specified column min value should be in the provided range.

Example:
```yaml
- function: shouldMinBeInRange
  column:
    - o_totalprice
  params: [100, 10000] # [min, max]
```

## shouldMeanBeInRange

The specified column mean value should be in the provided range.

Example:
```yaml
- function: shouldMeanBeInRange
  column:
    - o_totalprice
  params: [100, 10000] # [min, max]
```

## shouldMedianBeInRange

The specified column median value should be in the provided range.

Example:
```yaml
- function: shouldMedianBeInRange
  column:
    - o_totalprice
  params: [100, 10000] # [min, max]
```

## shouldSumBeInRange

The specified column sum value should be in the provided range.

Example:
```yaml
- function: shouldSumBeInRange
  column:
    - o_totalprice
  params: [100, 10000] # [min, max]
```

## shouldStdevBeInRange

The specified column standard deviation value should be in the provided range.

Example:
```yaml
- function: shouldStdevBeInRange
  column:
    - o_totalprice
  params: [100, 10000] # [min, max]
```

## shouldLengthBeInRange

The specified column values should be strings with length between the provided range.

Example:
```yaml
- function: shouldLengthBeInRange
  column:
    - o_address
  params: [10, 1000] # [min, max]
```

## shouldBeJSONParseable

The specified column values should be able to be parsed into a JSON object successfully.

Example:
```yaml
- function: shouldBeJSONParseable
  column:
    - o_custom_attrs
```

## shouldBeDateParseable

The specified column values should be able to be parsed into a date successfully.

Example:
```yaml
- function: shouldBeDateParseable
  column:
    - o_due_date
```

## shouldMatchRegex

The specified column values should be strings and match the provided regular expression.

Example:
```yaml
- function: shouldMatchRegex
  column:
    - o_email
  params: ^a
```

## shouldNotMatchRegex

The specified column values should be strings and not match the provided regular expression.

Example:
```yaml
- function: shouldNotMatchRegex
  column:
    - o_email
  params: ^a
```

## shouldMatchRegexList

The specified column values should be strings and not match one of the provided regular expressions.

Example:
```yaml
- function: shouldMatchRegexList
  column:
    - o_email
  params: 
    - ^a
    - ^b
```

## shouldNotMatchRegexList

The specified column values should be strings and do not match any of the provided regular expressions.

Example:
```yaml
- function: shouldNotMatchRegexList
  column:
    - o_email
  params: 
    - ^a
    - ^b
```

# Table

These are built-in assertions that you can use to test against table columns or rows.

## tableRowCountEqual

The table row count should equal to the specified number.

Example:
```yaml
- function: tableRowCountEqual
  params: 1000
```

## tableRowCountInRange

The table row count should be in the specified range.

Example:
```yaml
- function: tableRowCountInRange
  params: [10, 1000] # [min, max]
```

## tableColumnCountEqual

The table column count should equal to the specified number.

Example:
```yaml
- function: tableColumnCountEqual
  params: 10
```

## tableColumnCountInRange

The table column count should be in the specified range.

Example:
```yaml
- function: tableColumnCountInRange
  params: [10, 1000] # [min, max]
```

## tableColumnMatchList

The table columns should match the exact list and the order should also be exactly the same.

Example:
```yaml
- function: tableColumnMatchList
  params: [id, name, created_at] # The order matters
```

## tableColumnMatchSet

The table columns should match the provided set.

Example:
```yaml
- function: tableColumnMatchSet
  params: [id, name, created_at]
```