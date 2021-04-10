## DataTypes 

- readyGo configuration must have  generic data-types in order to support varios programming languages and protocol data types and hence it has its own defined datatypes.
- Table below is definitions for all datatypes.

| readyGo | grpc    | goLang  | description                                     |
| ------- | ------- | ------- | ----------------------------------------------- |
| int     | int     | int     | 32 bit integer type                             |
| uint    | uint32  | uint32  | un-signed 32 bit integer type                   |
| long    | int64   | int64   | 64 bit integers.called as long integers as well |
| ulong   | uint64  | uint64  | un-signed 64 bit integers.                      |
| float   | float32 | float32 | 32 bit decimal float  type                      |
| double  | double  | float64 | 64 bit decimal type.callled as double as well   |
| bool    | bool    | bool    | boolean type. works only for true or false      |
| string  | string  | string  | string type. Array of characters.               |

-- All type can also be arrays. The below is how arrays are supported

| readyGo   | grpc             | goLang             | description                                     |
| --------- | ---------------  | ------------------ | ----------------------------------------------- |
| []int     | repeated int     | []int              | 32 bit integer type                             |
| []uint    | repeated uint32  | []uint32           | un-signed 32 bit integer type                   |
| []long    | repeated int64   | []int64            | 64 bit integers.called as long integers as well |
| []ulong   | repeated uint64  | []uint64           | un-signed 64 bit integers.                      |
| []float   | repeated float32 | []float32          | 32 bit decimal float  type                      |
| []double  | repeated double  | []float64          | 64 bit decimal type.callled as double as well   |
| []bool    | repeated bool    | []bool             | boolean type. works only for true or false      |
| []string  | repeated string  | []string           | string type. Array of characters.               |



- Check [User Configuration](https://github.com/JitenPalaparthi/readyGo/wiki/Configurations) to know how to use datatypes.