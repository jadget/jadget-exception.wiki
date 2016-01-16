# Error Codes
Optionally, exceptions can be tagged with error codes. Error codes are unique identifiers for a certain class of exceptions and can be used to provide the end user with a human readable "number" for searching for help and troubleshooting information.

Error codes are typically provided via an enum. Example (can be used as template for own implementations):
```java
package net.jadget.exception.example;

import net.jadget.exception.ErrorCode;
import net.jadget.exception.util.ErrorCodeUtil;

/**
 * Error codes for MyApplication.
 */
public enum MyErrorCode implements ErrorCode {
    /**
     * Some error occurred.
     */
    SOME_ERROR(1, "SomeError"),
    
    /**
     * Another error occurred.
     */
    ANOTHER_ERROR(2, "AnotherError")
    
    ;

    @Override
    public int getIntValue() {
        return code;
    }

    @Override
    public String getName() {
        return name;
    }
    
    @Override
    public String toString() {
        return ErrorCodeUtil.formatErrorCode(this);
    }

    private MyErrorCode(int code, String name) {
        this.code = code;
        this.name = name;
    }
    
    private final int code;
    private final String name;
}
```

To use the error code simply attach it to the exception with the `withErrorCode()` method. Example:
```java
throw new MyException("ouch").withErrorCode(MyErrorCode.SOME_ERROR);
```

## Error Scopes
to be documented