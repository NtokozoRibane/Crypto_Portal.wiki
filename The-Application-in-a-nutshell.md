## Software Architecture and Design High level overview

![](https://github.com/NtokozoRibane/Crypto_Portal/blob/master/Images/SoftwareArchitectur.JPG)

## Description of the Software's subsections
### * Activity Diagram showing actions where user interacts with software

![](https://github.com/NtokozoRibane/Crypto_Portal/blob/master/Images/Activity%20Diagram.jpg)
The user opens the software, if they already have a portfolio, they sign in, if not, they sign up. Upon unsuccessful sign in or sign up attempt, they get an error message. If the sign in or sign up was successful, they are redirected to the main page where they have options of viewing the profile, viewing the news, encrypting and decrypting tokens. By viewing the profile, they can edit it and add tokens.

### * Use case Diagram showing how user interacts with software

![](https://github.com/NtokozoRibane/Crypto_Portal/blob/master/Images/Use%20Case%20Diagram.jpg)
- When a user signs up, the software confirms the password and displays an error message only if the password is incorrect.
- When a user signs in, the software verifies the password and displays an error message only if the password is incorrect.
- A user can view their profile. The software lets the user edit their profile only if they choose to. The software also lets the user add tokens only if they want to.
- If the user signs in to view the news the software displays the news articles.
- If the user signs in to encrypt the tokens, the software displays the code.
- If the user signs in to decrypt the the tokens, the software displays the name/original token.

### * Class diagram showing the objects we will use

![](https://github.com/NtokozoRibane/Crypto_Portal/blob/master/Images/Class%20Diagram.jpg)

