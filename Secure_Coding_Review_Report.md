# Secure Coding Review Report

## Project Title

Secure Coding Review of a Python Login Application

## Objective

The objective of this review is to identify security vulnerabilities in a simple Python login application and recommend secure coding practices.

## Application Overview

The reviewed application is a basic login system that accepts a username and password from the user and checks them against hardcoded credentials.

## Source Code Reviewed

```python
username = input("Enter username: ")
password = input("Enter password: ")

if username == "admin" and password == "1234":
    print("Login Successful")
else:
    print("Login Failed")
```

## Vulnerabilities Identified

### 1. Hardcoded Credentials

**Description:** Username and password are stored directly in the source code.

**Risk:** Attackers who gain access to the source code can easily discover valid credentials.

**Severity:** High

### 2. Plain Text Password Handling

**Description:** Passwords are handled and compared in plain text.

**Risk:** Sensitive information may be exposed if the application is compromised.

**Severity:** High

### 3. Lack of Input Validation

**Description:** User input is accepted without validation or sanitization.

**Risk:** Poor input handling can lead to security issues in larger applications.

**Severity:** Medium

## Recommendations

### 1. Use Password Hashing

Store passwords using secure hashing algorithms such as bcrypt instead of plain text.

### 2. Secure Credential Storage

Store credentials in a secure database or authentication service rather than in source code.

### 3. Implement Input Validation

Validate and sanitize user inputs before processing them.

### 4. Follow Secure Authentication Practices

Use multi-factor authentication (MFA) and enforce strong password policies.

## Conclusion

The reviewed application contains several common security weaknesses, including hardcoded credentials, plain text password handling, and insufficient input validation. Implementing the recommended security measures will significantly improve the application's security posture.
