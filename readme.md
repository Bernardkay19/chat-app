Project Documentation: Caesar Chat
Overview
Caesar Chat is a simple, real-time messaging application that uses the classic Caesar cipher for message encryption and decryption. The application is built as a single-file web app, demonstrating the use of modern web technologies to create a functional and interactive chat experience. All messages are stored in a public, cloud-based database, allowing anyone with the correct key to read the encrypted content.

Features
Real-time Chat: Users can send messages that appear instantly for everyone else in the chat.

Caesar Cipher Encryption: Messages are encrypted locally on the user's device before being sent to the database. The user provides an encryption key (a number from 0 to 25).

Caesar Cipher Decryption: Any user in the chat can decrypt messages by entering the correct key.

Anonymous User IDs: Each user is automatically assigned a unique, anonymous User ID via Firebase Authentication.

Public Data Storage: All messages are saved to a publicly accessible Firestore database collection, enabling a shared chat experience.

Responsive UI: The interface is built with Tailwind CSS, making it look modern and function well on both desktop and mobile devices.

How It Works

1. Encryption and Decryption
   The core of the application's security is the Caesar cipher.

The caesarEncrypt function takes a text string and a numerical key. It shifts each letter of the alphabet forward by the number of places specified by the key, leaving non-alphabetical characters unchanged.

The caesarDecrypt function performs the reverse operation. It calculates the decryption key (26 minus the encryption key) and shifts each letter back to its original position.

2. Database Integration (Firestore)
   The application uses Google Firestore for persistent storage and real-time data synchronization.

Collection Path: All messages are stored in a public collection with the path: /artifacts/{appId}/public/data/caesar_public_chat. This ensures all users on the same Canvas see the same messages.

Real-time Listener: An onSnapshot listener is attached to the Firestore collection. This listener automatically updates the chat UI whenever a new message is added or an existing one is changed, without requiring the user to refresh the page.

Data Structure: Each message is stored as a document with the following fields:

encrypted_message: The encrypted text string.

senderId: The unique ID of the user who sent the message.

timestamp: The server-side timestamp, used to order the messages chronologically.

3. Authentication
   The app uses Firebase Anonymous Authentication to give each user a unique identity. This prevents users from needing to log in and still allows the application to differentiate between messages sent by different people. The unique ID is displayed on the screen so users can identify each other.

Usage Guide
Launch the App: Open the Canvas on your device. It will automatically connect to the shared chat.

Identify Yourself: Your unique User ID will be displayed at the top of the screen. Share a part of it with your friends so they know who you are.

Send a Message:

Type your message into the Type your message... input field.

Enter a key (a number from 0 to 25) in the input next to it.

Click the Send button. The message will appear in the chat, but it will be encrypted.

Decrypt a Message:

To read an encrypted message, enter the correct key (the number used by the sender) into the Enter Decryption Key input field.

Click the Decrypt button on the message. The text will instantly be decrypted and become readable.

Important Note: The chat is public. Anyone who joins the chat will be able to see all the encrypted messages.

Technical Stack
Frontend: HTML5, CSS3

Styling: Tailwind CSS

Interactivity: JavaScript (ES6+)

Backend & Database: Firebase Firestore and Firebase Authentication

Potential Improvements
Add a key-sharing mechanism (e.g., a modal window) to make it easier for users to share keys for private conversations.

Implement a more complex encryption algorithm, such as the Vigenère cipher, for enhanced security.

Allow users to choose an avatar or a nickname instead of a User ID.
