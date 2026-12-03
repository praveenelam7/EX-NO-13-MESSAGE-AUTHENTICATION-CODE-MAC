# EX-NO-13-MESSAGE-AUTHENTICATION-CODE-MAC

## AIM:
To implement MESSAGE AUTHENTICATION CODE(MAC)

## ALGORITHM:

1. Message Authentication Code (MAC) is a cryptographic technique used to verify the integrity and authenticity of a message by using a secret key.

2. Initialization:
   - Choose a cryptographic hash function \( H \) (e.g., SHA-256) and a secret key \( K \).
   - The message \( M \) to be authenticated is input along with the secret key \( K \).

3. MAC Generation:
   - Compute the MAC by applying the hash function to the combination of the message \( M \) and the secret key \( K \): 
     \[
     \text{MAC}(M, K) = H(K || M)
     \]
     where \( || \) denotes concatenation of \( K \) and \( M \).

4. Verification:
   - The recipient, who knows the secret key \( K \), computes the MAC using the received message \( M \) and the same hash function.
   - The recipient compares the computed MAC with the received MAC. If they match, the message is authentic and unchanged.

5. Security: The security of the MAC relies on the secret key \( K \) and the strength of the hash function \( H \), ensuring that an attacker cannot forge a valid MAC without knowledge of the key.

## Program:
```
#include <stdio.h>
#include <string.h>

#define MAX 100

int main()
{
    char message[MAX], key[MAX];
    int i;
    unsigned int mac = 0;

    printf("Enter the message: ");
    fgets(message, MAX, stdin);

    printf("Enter the secret key: ");
    fgets(key, MAX, stdin);

    message[strcspn(message, "\n")] = '\0';
    key[strcspn(key, "\n")] = '\0';

    int keyLen = strlen(key);

    for (i = 0; message[i] != '\0'; i++)
    {
        mac = (mac * 31 + message[i] + key[i % keyLen]) % 100000;
    }

    printf("\nMessage: %s", message);
    printf("\nGenerated MAC: %u\n", mac);

    return 0;
}
```
## Output:

<img width="1588" height="751" alt="image" src="https://github.com/user-attachments/assets/1490f772-7b5a-48d4-a227-d1525b320b6d" />

## Result:
The program is executed successfully.
