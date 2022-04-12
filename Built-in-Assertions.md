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

The params field is a string representing the data type. The valid types are determined by the current backend implementation. For example, valid types for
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

The params field is a string representing the data type. The valid types are determined by the current backend implementation. For example, valid types for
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