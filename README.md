# QDotCrypt – Quantum Dot RNG-Based Secure Message Encryptor

![The script making a key, then encrypting and decrypting a message](docs/run.png)

**How quantum is it?** Ordinary encryption. The key comes from normal random numbers, **so do not use it for real secrets**.

This project uses simulated quantum dot-inspired randomness to generate secure encryption keys. These keys are used to encrypt and decrypt messages using symmetric encryption.

## Features
- Generates a base64-encoded encryption key using QD-inspired logic
- Encrypts user messages securely
- Decrypts encrypted messages using the same key
- Demonstrates how quantum randomness strengthens encryption

## Technologies Used
- Python
- NumPy
- Cryptography (Fernet)

## Created by
Aarti Panchal  
B.Tech AIML, PES University  
April 2025

## Why I built it

I wanted to see where random numbers matter most, and keys are the clearest case.

## What I learned

Encryption is only as strong as the key, and the key is only as good as its randomness.

## With more time

Make the key with the operating system's secure random source.

## Status

Finished. One of seven small projects from April 2025, my second semester. All seven are together in [Quantum.projects](https://github.com/Aarti-panchal01/Quantum.projects).
