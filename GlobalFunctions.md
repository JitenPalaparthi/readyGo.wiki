## Global Functions

- Functions return values to fields in readyGo models. They are generally used to supply default values , formatted values , date time realted and many more.

- Currenlty all functions should be called as **global.functionName()** .

- The below is the list of available functions

```
// GetCurrentDateTimeInStr is to get the current date and time in string format
func GetCurrentDateTimeInStr() string {
	return time.Now().String()
}

// GetCurrentDateTimeInTime is to get the current date and time in string format
func GetCurrentDateTimeInTime() time.Time {
	return time.Now()
}

// GetDefaultStr is to get the default value which is of string type
func GetDefaultStr(in string) string {
	return in
}

// GetDefaultInt is to get the default integer value
func GetDefaultInt(in int32) int32 {
	return in
}

// GetDefaultLong is to get the default int64 value
func GetDefaultLong(in int64) int64 {
	return in
}

// GetDefaultBool is to get the default bool value
func GetDefaultBool(in bool) bool {
	return in
}
```
