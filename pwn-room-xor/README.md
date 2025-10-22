# Room: PWN — XOR Cipher (TryHackMe)

## Objective
Recover the flag hidden in ciphertexts using XOR and a known plaintext.

## Tools Used
- Wireshark (for packet capture inspection)  
- Python (for XOR operations)  

## Approach
1. Exported the two ciphertexts from the challenge (sanitized).  
2. XORed the ciphertexts (`ct1 ⊕ ct2`) to remove the shared keystream.  
3. Applied known plaintext to extract the keystream and recover the target plaintext.  

### Python Snippet (sanitized)
```python
import sys
a = open(sys.argv[1],"rb").read()
b = open(sys.argv[2],"rb").read()
res = bytes([x ^ y for x,y in zip(a,b)])
print(res.hex())
