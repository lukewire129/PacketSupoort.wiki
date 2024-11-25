1. Byte Print
```chsarp
byte b = 0x40;
Console.WriteLine($"HexString Result: {b.ToHexString()}");
Console.WriteLine($"ASCIIString Result: {b.GetString()}");

// output
// HexString Result : 40
// ASCIIString Result : @
```

2. Byte Array Print
```chsarp
byte[] packet = new byte[5]{0x40,0x41,0x42,0x43,0x44};
Console.WriteLine($"HexString Result: {packet.ToHexString()}");
Console.WriteLine($"ASCIIString Result: {packet.GetString()}");


// output
// HexString Result : 4041424344 
// ASCIIString Result : @ABCDE
```