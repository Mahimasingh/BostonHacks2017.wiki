# Introduction
Medifi is an Android application to share Medical Documents securely via NFC/Email. It stores cholesterol level, insulin level, STD proof, cancer and basic vital details of a user in Blockchain. The medical documents are uploaded by verified license holding doctors who tested the users. On a broader level, this application is used to share medical documents in a secure and indirect way. The target audience would include sperm donors, blood donors, dating couples to check their STD status and by local institutions. It would help users to share information without embarrassment. Also users would have access to their medical reports without needing to wait for 30 days.

# Users
1. Android users
2. Doctors

# Domain Relationships

1. Android users can see their report which is uploaded by doctor. But they can only access the hash produced by IPFS. To get the original report, IPFS takes the hash as input and produces the original report.
2. Doctors record extensive medical information of their patients and upload the verified medical file to the application to produce a hash.
3. Android users can exchange the hashes by bumping phones with other users or sending files via email.

# Security Measures

1. The original files or hashes are not stored on my database.
2. The hashes are stored on a decentralized Ethereum Platform.
3. Even if the server fails, the original files are well protected.
4. Each user gets a prompted message when someone tries to access their medical file if they wish to share the document.
5. The application is deployed on a safe cloud network : OpenShift

# External API in use

1. Solidity Ethereum
2. IPFS
3. Embark
4. Boostrap

# Hardware requirements

1. Android Oreo 8.0


