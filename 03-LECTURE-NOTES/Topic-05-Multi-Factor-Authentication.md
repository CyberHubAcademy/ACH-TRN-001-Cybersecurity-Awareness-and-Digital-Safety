
# TOPIC 05: MULTI-FACTOR AUTHENTICATION (MFA)

**Programme:** ACH-TRN-001 – Cybersecurity Awareness and Digital Safety  
**Training Provider:** ALGURAWY CYBERHUB ACADEMY  
**Parent Organisation:** ALGURAWY CYBERHUB SOLUTIONS LTD  
**Training Duration:** 2 Days  
**Target Audience:** Government Officials, NGO Employees, NYSC Members, Teachers, Corporate Employees and General Participants  
**Difficulty Level:** Beginner  

---

## 1. Introduction

Passwords are commonly used to protect digital accounts. However, passwords alone do not provide sufficient protection against modern cyber threats.

A password may be stolen through phishing, exposed in a data breach, guessed by attackers or reused across multiple websites. When an attacker obtains a user's password, they may attempt to access the associated account.

Multi-Factor Authentication (MFA) provides an additional layer of protection by requiring users to verify their identity using more than one type of authentication factor.

For example, when accessing an email account, a user may be required to:

1. Enter their password.
2. Approve a sign-in request through an authenticator application.

Even if an attacker obtains the password, the additional authentication requirement may prevent unauthorised access.

MFA is an important security control for personal accounts, government institutions, NGOs, educational institutions and businesses.

## 2. Learning Outcomes

At the end of this topic, participants should be able to:

1. Explain authentication and its importance in cybersecurity.
2. Differentiate authentication from authorisation.
3. Explain the meaning and purpose of MFA.
4. Identify the three major categories of authentication factors.
5. Differentiate MFA from two-step verification.
6. Identify common MFA technologies and methods.
7. Recognise MFA-related attacks, including OTP theft and MFA fatigue.
8. Demonstrate safe MFA configuration using an authorised demonstration account.
9. Explain the importance of recovery codes and backup authentication methods.
10. Apply MFA security practices in personal and organisational environments.

## 3. Understanding Authentication

### 3.1 What Is Authentication?

Authentication is the process of verifying that a person, device or system is genuinely who or what it claims to be.

When someone logs into an email account, the service attempts to verify the identity of that person before granting access.

Common authentication methods include:

- Passwords.
- Personal Identification Numbers (PINs).
- Fingerprints.
- Facial recognition.
- Authentication applications.
- Hardware security keys.
- Passkeys.

### 3.2 Authentication Versus Authorisation

These two concepts are related but have different meanings.

| Concept | Meaning | Example |
|---|---|---|
| Authentication | Verifies who a user is. | Confirming that an employee is the legitimate account holder. |
| Authorisation | Determines what an authenticated user is permitted to access or do. | Allowing an employee to view documents but not modify financial records. |

**Practical example:**

An employee signs into an organisational information system using a password and MFA.

- Authentication confirms the employee's identity.
- Authorisation determines whether the employee can access payroll records, student information or administrative functions.

A person may successfully authenticate but still be denied access to a particular resource because they do not have the required permission.

## 4. Why Password-Only Authentication Is Not Enough

Passwords remain important, but they have several weaknesses.

### 4.1 Password Theft

Attackers may use phishing messages, fake login pages or malicious applications to trick users into disclosing passwords.

### 4.2 Password Reuse

Using the same password across multiple services increases risk.

If one service experiences a data breach, attackers may attempt to use the exposed credentials on other platforms.

### 4.3 Weak Passwords

Passwords based on names, dates of birth, telephone numbers or common words may be easier to guess.

### 4.4 Data Breaches

A service provider may experience a security incident that exposes user credentials.

### 4.5 Social Engineering

An attacker may impersonate an IT officer, manager or service provider to persuade someone to disclose their password.

### 4.6 Automated Credential Attacks

Attackers may use automated tools to test previously exposed username and password combinations against other services.

**Important lesson:** A strong, unique password is essential, but adding another independent authentication factor provides additional protection.

## 5. Understanding Multi-Factor Authentication

### 5.1 Definition

Multi-Factor Authentication (MFA) is an authentication method that requires a user to provide two or more different categories of authentication factors to verify their identity.

MFA is designed to reduce the likelihood of unauthorised access when one authentication factor has been compromised.

### 5.2 The Three Major Authentication Factors

Authentication factors are generally grouped into three categories.

#### A. Something You Know

Information that the user knows.

Examples:

- Password.
- PIN.
- Passphrase.
- Security answer.

#### B. Something You Have

A physical device or possession controlled by the user.

Examples:

- Smartphone containing an authenticator application.
- Hardware security key.
- Registered authentication token.
- Smart card.

#### C. Something You Are

A biometric characteristic used to verify identity.

Examples:

- Fingerprint.
- Facial recognition.
- Iris recognition.

### 5.3 Understanding Independent Factors

MFA requires different categories of authentication factors.

For example:

| Authentication Combination | MFA? | Explanation |
|---|---|---|
| Password + PIN | No, generally not | Both are something the user knows. |
| Password + authenticator application | Yes, when independently implemented | Knowledge factor plus possession factor. |
| Password + fingerprint | Yes, when independently implemented | Knowledge factor plus biometric factor. |
| Password + hardware security key | Yes | Knowledge factor plus possession factor. |
| Password + another password | No | Both are knowledge factors. |

A service may use multiple verification steps without necessarily using multiple authentication factors.

**Key point:** The number of steps does not automatically determine whether a process qualifies as MFA. The categories of factors matter.

## 6. MFA, Two-Factor Authentication and Two-Step Verification

These terms are related but are not always interchangeable.

### 6.1 Multi-Factor Authentication (MFA)

MFA requires two or more different authentication factor categories.

### 6.2 Two-Factor Authentication (2FA)

2FA is a form of MFA that requires exactly two different authentication factors.

### 6.3 Two-Step Verification (2SV)

Two-step verification describes a process involving two verification steps. Depending on how the service implements it, both steps may not necessarily represent different factor categories.

| Term | Description |
|---|---|
| MFA | Two or more different authentication factor categories. |
| 2FA | Exactly two different authentication factor categories. |
| 2SV | Two verification steps; the factors may differ depending on implementation. |

Service providers may use these terms differently. Participants should examine the actual security method rather than relying only on the terminology displayed by a platform.

## 7. Common MFA Methods

### 7.1 Authenticator Applications

Authenticator applications generate time-based verification codes or provide authentication approvals.

Examples include:

- Microsoft Authenticator.
- Google Authenticator.
- Other reputable authenticator applications.

**How they work:**

1. The user enables MFA on an account.
2. The account service provides a setup process, often involving a QR code.
3. The user registers the authenticator application.
4. The application generates verification codes or supports sign-in approvals.
5. The user provides the requested verification when signing in.

**Security considerations:**

- Protect the smartphone with a screen lock.
- Do not share authentication codes.
- Do not install authenticator applications from untrusted sources.
- Review backup and account recovery arrangements.
- Protect the device used for authentication.

### 7.2 Push Notifications

Some authentication services send a notification to a registered device.

The user receives a sign-in request and must approve or deny it.

**Security considerations:**

- Approve only sign-in requests personally initiated.
- Deny unexpected authentication requests.
- Report repeated unexplained requests.
- Never approve a request simply because it appears repeatedly.

### 7.3 Hardware Security Keys

A hardware security key is a physical device used to authenticate a user.

It may connect through USB, NFC or another supported interface.

Examples include security keys that support FIDO2 and WebAuthn standards.

Hardware security keys can provide strong protection against phishing when correctly implemented.

**Security considerations:**

- Purchase keys from trusted suppliers.
- Register a backup key where supported.
- Keep the key physically secure.
- Follow the account provider's recovery instructions if the key is lost.

### 7.4 Passkeys

Passkeys are a modern authentication method based on public-key cryptography.

They allow users to sign in using a registered device or security mechanism without manually entering a traditional password.

Passkeys are designed to resist common password-based attacks and can provide phishing-resistant authentication when implemented using supported standards.

**Examples of passkey authentication:**

- Unlocking a device with a fingerprint.
- Using facial recognition to authorise a sign-in.
- Using a device PIN to unlock a passkey.

The biometric or PIN normally unlocks the credential locally; the service verifies the cryptographic authentication response.

**Important:** A passkey is not simply a fingerprint stored on a website. It uses cryptographic credentials associated with the account and authentication system.

### 7.5 SMS Verification Codes

Some platforms send a one-time code through SMS.

For example, a user may receive a temporary code after entering a password.

**Limitations:**

- SMS messages may be intercepted or exposed.
- SIM-swap attacks may allow criminals to take control of a telephone number.
- Attackers may trick users into disclosing verification codes.
- Telephone network availability may affect delivery.

SMS-based MFA is generally preferable to password-only authentication, but stronger methods should be considered where available.

### 7.6 Email Verification Codes

Some services send a verification code to a registered email address.

This method may provide additional verification, but its effectiveness depends on the security of the email account itself.

If an attacker already controls the email account, the verification code may also be exposed.

### 7.7 Biometric Authentication

Biometric authentication uses physical or behavioural characteristics to verify identity.

Examples include fingerprints and facial recognition.

Biometrics can improve convenience, but they also require appropriate privacy and security protections.

Unlike passwords, biometric characteristics cannot simply be changed if compromised.

Organisations should consider applicable privacy requirements and avoid collecting biometric information unnecessarily.

## 8. Phishing-Resistant Authentication

Not all MFA methods provide the same level of protection.

Some methods can still be exploited through phishing and social engineering.

### 8.1 What Is Phishing-Resistant Authentication?

Phishing-resistant authentication is designed to prevent attackers from successfully reusing authentication credentials on a fake website.

FIDO2 security keys and appropriately implemented passkeys using WebAuthn provide strong phishing resistance because authentication is bound to the legitimate service's origin.

### 8.2 Why It Matters

Consider this example:

An employee receives an email claiming that their organisational account will be suspended unless they sign in immediately.

The employee clicks a link and opens a fake login page.

If the employee enters a password and a code into the fake website, an attacker may capture those details.

Phishing-resistant authentication helps prevent this type of credential capture because the authentication process is cryptographically associated with the legitimate website.

### 8.3 Recommended Practice

Where supported by an organisation's systems:

1. Prioritise passkeys or FIDO2 security keys.
2. Use reputable authenticator applications where stronger options are unavailable.
3. Avoid relying on SMS as the only additional authentication method where alternatives exist.
4. Train employees to recognise unexpected authentication requests.
5. Maintain secure account recovery procedures.

## 9. Common MFA-Related Attacks

MFA improves security but does not eliminate every authentication threat.

### 9.1 OTP Theft

OTP means One-Time Password.

It is a temporary verification code used during authentication.

Attackers may impersonate a bank, service provider, IT officer or administrator and request a user's verification code.

**Example:**

A person receives a telephone call from someone claiming to be an IT support officer.

The caller says:

"Your account is being upgraded. Please read the verification code sent to your phone."

The person discloses the code, allowing the attacker to attempt unauthorised access.

**Prevention:**

- Never disclose OTPs.
- Do not send verification codes to another person.
- Do not share screenshots containing authentication codes.
- Contact the organisation through an independently verified communication channel.

### 9.2 MFA Fatigue Attack

An MFA fatigue attack occurs when an attacker repeatedly sends authentication approval requests to a user in an attempt to make the user approve one accidentally or out of frustration.

This may also be called push bombing.

**Example:**

An employee receives several sign-in approval notifications despite not attempting to access their account.

The attacker hopes the employee will eventually approve one request.

**Prevention:**

1. Deny unexpected requests.
2. Never approve an authentication request that you did not initiate.
3. Report repeated notifications to the IT or security team.
4. Change compromised credentials through the official service.
5. Follow the organisation's incident response procedure.

### 9.3 SIM-Swap Attack

A SIM-swap attack occurs when a criminal fraudulently obtains control of a victim's telephone number through a telecommunications provider or other means.

The attacker may then receive SMS verification messages intended for the legitimate account holder.

**Prevention:**

- Avoid depending solely on SMS-based MFA for critical accounts.
- Protect telecommunications accounts with available security controls.
- Contact the mobile network provider immediately if unexpected loss of service suggests possible SIM compromise.
- Notify affected service providers where necessary.

### 9.4 Authentication Phishing

Attackers may create fake sign-in pages designed to collect passwords and verification codes.

Some sophisticated attacks attempt to relay authentication sessions in real time.

**Prevention:**

- Check website addresses carefully.
- Access important services using trusted bookmarks or official applications.
- Avoid signing in through unexpected email links.
- Prefer phishing-resistant authentication where available.

### 9.5 Social Engineering

Attackers may impersonate trusted individuals to manipulate users into approving authentication requests or disclosing sensitive information.

**Prevention:**

- Verify requests independently.
- Follow official organisational procedures.
- Do not bypass security controls because someone claims to be senior or urgent.
- Report suspicious requests.

## 10. Safe MFA Configuration

Participants should understand how to enable MFA without exposing real credentials or personal information during training.

### 10.1 General Configuration Procedure

The exact process differs between platforms. The following is a general guide.

1. Open the official website or application.
2. Sign in through the normal authorised process.
3. Navigate to the account's security settings.
4. Locate the MFA, two-step verification or sign-in security option.
5. Select an available authentication method.
6. Follow the platform's official registration instructions.
7. Complete the verification process.
8. Review available backup methods.
9. Generate recovery codes if the service provides them.
10. Store recovery information securely.
11. Confirm that the configuration is working.
12. Review account security periodically.

**Important:** Never enable MFA through a suspicious email link or an unverified website.

### 10.2 Recovery Codes

Recovery codes are backup credentials that may allow users to regain access when their normal authentication method is unavailable.

For example, a person may lose their smartphone containing an authenticator application.

A recovery code may provide an alternative account recovery route, depending on the platform.

**Recovery code security:**

- Store recovery codes in a secure location.
- Do not share them with colleagues or strangers.
- Do not store them in publicly accessible documents.
- Do not send them through ordinary messaging platforms.
- Replace or regenerate them if they may have been exposed.
- Follow the service provider's instructions.

Recovery codes should be treated as sensitive authentication information.

### 10.3 Backup Authentication Methods

Where supported, users should configure appropriate backup methods.

Examples include:

- A second registered security key.
- A supported backup authenticator.
- An official account recovery method.
- A securely stored recovery code.

Backup methods should receive the same level of protection as the primary authentication method.

### 10.4 What to Do When an MFA Device Is Lost

If a smartphone or security key used for MFA is lost:

1. Use the platform's official account recovery process.
2. Contact the organisation's authorised IT or security team if the account is organisational.
3. Revoke or remove the lost device where supported.
4. Review recent account activity.
5. Change the account password if compromise is suspected.
6. Register a replacement authentication method.
7. Review backup methods and recovery information.
8. Report any suspicious account activity.

Do not attempt to bypass organisational authentication controls.

## 11. MFA in Different Organisations

MFA is relevant across different professional environments.

### 11.1 Government Institutions

Government employees may access sensitive administrative records, internal correspondence and official databases.

Recommended practices include:

- MFA for official email accounts.
- MFA for remote access and administrative systems.
- Strong authentication for privileged accounts.
- Secure recovery procedures.
- Prompt reporting of suspicious sign-in activity.

### 11.2 Non-Governmental Organisations

NGOs may manage donor records, beneficiary information, financial documents and project data.

Recommended practices include:

- MFA for organisational email.
- MFA for cloud storage and collaboration platforms.
- MFA for financial and donor-management systems.
- Secure access for remote employees.
- Staff awareness training.

### 11.3 Educational Institutions

Educational institutions may manage student records, examination information, staff accounts and learning management systems.

Recommended practices include:

- MFA for administrative accounts.
- Strong authentication for staff email.
- Protection of student information systems.
- Secure access to learning platforms.
- Appropriate access restrictions for privileged accounts.

### 11.4 Corporate Organisations

Businesses may rely on cloud applications, financial systems, customer records and remote access technologies.

Recommended practices include:

- MFA for business email.
- MFA for remote access.
- MFA for financial and cloud administration.
- Strong protection of privileged accounts.
- Monitoring of suspicious authentication activity.

### 11.5 Personal Digital Accounts

Individuals should consider enabling MFA on important accounts, particularly:

- Primary email accounts.
- Banking and financial accounts where supported.
- Cloud storage.
- Social media.
- Professional accounts.
- Online learning platforms.

## 12. Practical Activity: Identifying Authentication Factors

Read each example and identify the authentication factor category.

| Example | Authentication Factor |
|---|---|
| Entering a password | Something you know |
| Using a fingerprint | Something you are |
| Presenting a registered hardware security key | Something you have |
| Entering a PIN | Something you know |
| Using a registered smartphone authenticator | Something you have |
| Facial recognition | Something you are |

### Activity Questions

1. Why is a password considered something you know?
2. Why is a hardware security key considered something you have?
3. Why is a fingerprint considered something you are?
4. Does using two passwords qualify as MFA? Explain.
5. Give one example of MFA suitable for an organisational email account.

## 13. Practical Activity: Recognising MFA Scams

### Scenario A: Unexpected Authentication Request

An employee receives five authentication approval notifications while not attempting to sign in.

**Questions:**

1. Should the employee approve any of the requests?
2. What type of attack may be taking place?
3. What should the employee do?
4. Who should be informed?

### Scenario B: Verification Code Request

A caller claims to be from a bank and asks the participant to disclose an OTP to prevent account suspension.

**Questions:**

1. Is the request legitimate based on the information provided?
2. Should the participant disclose the code?
3. What social engineering technique may be involved?
4. What should the participant do next?

### Scenario C: Lost Smartphone

An employee loses the smartphone used to approve organisational sign-ins.

**Questions:**

1. What immediate steps should be taken?
2. Why should the lost device be removed from the account where appropriate?
3. What backup authentication method may be used?
4. Why should the incident be reported?

## 14. Facilitator Demonstration

### Demonstration: Understanding an MFA Setup Process

**Objective:** Help participants understand how MFA registration works.

**Equipment:**

- Facilitator computer.
- Projector.
- Demonstration account or approved training environment.
- Smartphone with an authenticator application, where appropriate.

**Procedure:**

1. Explain the purpose of MFA.
2. Show the location of security settings in an approved demonstration environment.
3. Identify the available authentication methods.
4. Explain the registration process.
5. Demonstrate how a verification request works using a controlled training account.
6. Explain recovery codes without displaying or distributing real codes.
7. Demonstrate how to identify an unexpected authentication request.
8. Explain how to report suspicious activity.

**Safety requirements:**

- Use a dedicated demonstration account.
- Do not display personal accounts.
- Do not collect participants' passwords.
- Do not request participants' OTPs.
- Do not photograph recovery codes.
- Do not record participants' biometric information.
- Do not configure accounts without the account owner's informed consent.

If a live demonstration is unavailable, use screenshots, a mock interface or a facilitator-led simulation.

## 15. Knowledge Check

Answer the following questions.

1. What does MFA stand for?
2. What is the main purpose of MFA?
3. Identify the three major authentication factor categories.
4. Is a password and PIN combination necessarily MFA? Explain.
5. What is the difference between authentication and authorisation?
6. Give two examples of possession-based authentication.
7. What is an authenticator application?
8. What is an MFA fatigue attack?
9. Why should OTPs never be disclosed to another person?
10. What are recovery codes used for?
11. What is one limitation of SMS-based authentication?
12. What is phishing-resistant authentication?
13. What should a user do after receiving an unexpected authentication request?
14. Why should backup authentication methods be protected?
15. Give two organisational systems that should be protected with MFA.

## 16. Suggested Facilitator Answers

1. Multi-Factor Authentication.
2. To strengthen identity verification by requiring different authentication factor categories.
3. Something you know, something you have and something you are.
4. No. Both are generally knowledge factors.
5. Authentication verifies identity, while authorisation determines permitted access.
6. A registered smartphone authenticator and a hardware security key.
7. An application that generates verification codes or supports authentication approvals.
8. Repeated authentication approval requests intended to make a user approve one accidentally or out of frustration.
9. An attacker may use the code to attempt unauthorised account access.
10. To support account recovery when the normal authentication method is unavailable.
11. SMS codes may be exposed through SIM-swap attacks, interception or social engineering.
12. Authentication designed to prevent credentials from being successfully reused on fake websites.
13. Deny the request and report it through the appropriate security channel.
14. Attackers may exploit poorly protected backup methods to regain account access.
15. Organisational email, financial systems, cloud storage or administrative platforms.

## 17. Key Security Recommendations

Participants should adopt the following practices:

1. Enable MFA on important accounts.
2. Use unique and strong passwords.
3. Prefer phishing-resistant authentication where supported.
4. Protect authenticator applications and registered devices.
5. Never disclose OTPs or recovery codes.
6. Deny unexpected authentication requests.
7. Avoid relying solely on SMS for critical accounts where stronger alternatives are available.
8. Secure backup authentication methods.
9. Report lost authentication devices promptly.
10. Review account security and sign-in activity periodically.
11. Use official account recovery procedures.
12. Follow organisational information security policies.

## 18. Ethical, Privacy and Professional Considerations

MFA training must respect participant privacy and the security of real accounts.

Facilitators must:

- Never request participants' real passwords.
- Never collect OTPs or authentication approval codes.
- Never photograph or retain recovery codes.
- Never collect fingerprints, facial templates or other biometric information.
- Never attempt to access another participant's account.
- Obtain consent before demonstrating any participant-owned device.
- Use synthetic identities and dedicated training accounts.
- Avoid exposing personal messages, financial information or private records.
- Ensure that demonstrations are authorised and conducted in controlled environments.

Participants must understand that authentication credentials are confidential and should not be disclosed to colleagues, instructors, callers or individuals claiming to provide technical support.

## 19. Glossary

| Term | Definition |
|---|---|
| Authentication | Process of verifying identity. |
| Authorisation | Process of determining permitted access. |
| MFA | Authentication using two or more different factor categories. |
| 2FA | Authentication using exactly two different factor categories. |
| 2SV | A process involving two verification steps. |
| OTP | One-Time Password; a temporary verification code. |
| PIN | Personal Identification Number. |
| Biometric Authentication | Identity verification using biological characteristics. |
| Authenticator Application | Application that generates authentication codes or supports sign-in approval. |
| Hardware Security Key | Physical device used for authentication. |
| Passkey | A cryptographic sign-in credential. |
| Recovery Code | Backup credential used to support account recovery. |
| MFA Fatigue | Repeated authentication requests intended to manipulate a user into approval. |
| SIM Swap | Fraudulent transfer or takeover of a telephone number. |
| Phishing-Resistant Authentication | Authentication designed to prevent credentials being reused on fraudulent websites. |
| FIDO2 | Standards supporting passwordless and phishing-resistant authentication. |
| WebAuthn | A web authentication standard supporting public-key-based authentication. |

## 20. Recommended Learning Resources

Participants and facilitators should consult the following authoritative resources:

1. **National Institute of Standards and Technology (NIST):** Digital Identity Guidelines, Special Publication 800-63B.  
   https://pages.nist.gov/800-63-4/sp800-63b.html

2. **Cybersecurity and Infrastructure Security Agency (CISA):** Implementing Phishing-Resistant MFA.  
   https://www.cisa.gov/resources-tools/resources/implementing-phishing-resistant-mfa

3. **FIDO Alliance:** Passkeys and FIDO Authentication.  
   https://fidoalliance.org/passkeys/

4. **Microsoft Support:** Microsoft Authenticator documentation.  
   https://support.microsoft.com/account-billing

5. **Google Account Help:** Google Account security and 2-Step Verification.  
   https://support.google.com/accounts/

6. **National Institute of Standards and Technology (NIST):** Digital Identity Guidelines.  
   https://pages.nist.gov/800-63-4/

Facilitators should verify the current versions of technical guidance before each training delivery.

---

## 21. Topic Summary

Multi-Factor Authentication provides an additional layer of protection by requiring users to demonstrate control of different authentication factor categories.

Participants should understand that:

- Passwords alone may be compromised.
- MFA strengthens account security.
- Authentication factors include knowledge, possession and biometric characteristics.
- Not every two-step process qualifies as MFA.
- Authenticator applications, security keys and passkeys provide useful authentication options.
- SMS and email verification have limitations.
- MFA fatigue, OTP theft and SIM-swap attacks remain important threats.
- Recovery methods must be protected.
- Unexpected authentication requests should be denied and reported.
- Real authentication credentials must remain private.

**Core message:** Never approve an unexpected sign-in request, and never disclose an OTP or recovery code to another person.

**ALGURAWY CYBERHUB ACADEMY**  
*Learn · Build · Secure*
