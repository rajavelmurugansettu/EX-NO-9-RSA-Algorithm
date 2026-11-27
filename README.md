# EX-NO-9-RSA-Algorithm

## AIM:
To Implement RSA Encryption Algorithm in Cryptography

## Algorithm:


Step 1: Design of RSA Algorithm  
The RSA algorithm is based on the mathematical difficulty of factoring the product of two large prime numbers. It involves generating a public and private key pair, where the public key is used for encryption, and the private key is used for decryption.

Step 2: Implementation in Python or C 
This algorithm can be implemented in languages like Python or C by performing large integer calculations for key generation, encryption, and decryption, utilizing libraries for modular arithmetic if necessary.

Step 3: Algorithm Description  
1. Key Generation:
   - Select two large prime numbers \( p \) and \( q \).
   - Calculate \( n = p \times q \), which will be used as the modulus.
   - Compute the totient \( \phi(n) = (p - 1)(q - 1) \).
   - Choose a public exponent \( e \) such that \( e \) is coprime with \( \phi(n) \).
   - Compute the private key \( d \), which is the modular inverse of \( e \) mod \( \phi(n) \).

2. Encryption:
   - Convert the plaintext message \( M \) into a numerical form \( m \) (such that \( 0 \le m < n \)).
   - Compute the ciphertext \( c \) using the formula: \( c = m^e \mod n \).

3. Decryption:
   - Use the private key \( d \) to recover \( m \) from \( c \) using: \( m = c^d \mod n \).
   - Convert \( m \) back into the original message \( M \).

Step 4: Mathematical Representation  
- Encryption: \( E(m) = m^e \mod n \)
- Decryption: \( D(c) = c^d \mod n \)

Step 5: **Security Foundation  
The security of RSA relies on the difficulty of factoring large numbers; thus, choosing sufficiently large prime numbers for \( p \) and \( q \) is crucial for security.

## Program:
#include <stdio.h>

int main()
{
    int p, q, n, phi, e, d = 0;
    int msg, c, m, i;

    printf("***** Simulation of RSA Encryption and Decryption *****\n");

    printf("Enter a prime number (p): ");
    scanf("%d", &p);

    printf("Enter another prime number (q): ");
    scanf("%d", &q);

    n = p * q;
    phi = (p - 1) * (q - 1);

    printf("Enter a value for public key exponent (e) such that 1 < e < %d:\n", phi);
    scanf("%d", &e);

    for (i = 1; i < phi; i++)
    {
        if ((e * i) % phi == 1)
        {
            d = i;
            break;
        }
    }

    printf("Public key: (n = %d, e = %d)\n", n, e);
    printf("Private key: (n = %d, d = %d)\n", n, d);

    printf("Enter the message to encrypt (as an integer): ");
    scanf("%d", &msg);

    c = 1;
    for (i = 0; i < e; i++)
        c = (c * msg) % n;

    printf("Encrypted message: %d\n", c);

    m = 1;
    for (i = 0; i < d; i++)
        m = (m * c) % n;

    printf("Decrypted message: %d\n", m);

    return 0;
}




## Output:
<img width="721" height="387" alt="Screenshot 2026-11-27 133501" src="https://github.com/user-attachments/assets/d8fc696d-fc16-443b-906e-2c956c4ffcf7" />



## Result:
 The program is executed successfully.
