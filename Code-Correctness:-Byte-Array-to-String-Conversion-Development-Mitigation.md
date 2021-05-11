Code correctness vulnerabilities occur when an Object API is not used properly or as intended. Code correctness vulnerabilities caused by byte array to string conversions may lead to data loss. This occurs because the conversion does not specify what will happen to any data that is outside of the applicable character set. This could also lead to a decrease in the level of security when binary data is needed to ensure proper security measures are followed.

Defense Against Code Correctness: Byte Array to String Conversion
Byte arrays containing non-character data should never be converted into a String because it may break functionality or cause larger security concerns. When converting binary data into a String object, it must first be encoded to ensure it will fit into the default character set.

## Examples

General Example
`…`

`FileInputStream fis = new FileInputStream(myFile);`

`byte[] byteArr = byte[BUFSIZE];`

`…`

`int count = fis.read(byteArr);`

`…`

`String fileString = new String(byteArr);`

`String fileSHA256Hex = DigestUtils.sha256Hex(fileString);`

`// use fileSHA256Hex to validate file`

`…`


## Explanation
The code above converts data into a String to create a hash. This would work fine if the information in myFile is encoded the same as the default character set, however if a different encoding is used, or is a binary file, information will be lost. This vulnerability would result in a less reliable SHA hash and could mean it’s easier to cause collisions, especially if any data outside of the default character set is represented by the same value, such as a question mark. 

## Recommendation
The code below uses a different variant of the API in Example 1 to prevent any validation problems:

`…`

`FileInputStream fis = new FileInputStream(myFile);`

`byte[] byteArr = byte[BUFSIZE];`

`…`

`int count = fis.read(byteArr);`

`…`

`byte[] fileSHA256 = DigestUtils.sha256(byteArr);`

`// use fileSHA256 to validate file, comparing hash byte-by-byte`

`…`

## Example
`@Override`

`public String convertTo(final byte[] source, final Type<String> type) {`

	`return (source != null) ? new String(source) : null;`

`}`

## Explanation
In the code above, a byte array is being converted into a string in the return statement. This could lead to data loss because it is unspecified what will happen to any data that is outside of the applicable character set. This could lead to data loss or a decrease in security when binary data is needed to ensure proper security measures are followed.

## Recommendation
If a byte array has to be converted to a String, it should first be encoded in a way such that it will fit into the default character set. This can be done by specifying the SHA (Secure Hash Algorithm).

`@Override`

`public String convertTo(final byte[] source, final Type<String> type) {`

	`return (source != null) ? DigestUtils.sha256(source): null;`

`}`


Resources
1.	https://vulncat.fortify.com/en/detail?id=desc.semantic.java.code_correctness_byte_array_to_string_conversion#Java%2fJSP
