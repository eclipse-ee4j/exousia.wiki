# Jakarta Authorization 3.0 TCK (Java SE 21 + Java SE 17)

- [x] Organization Name ("Organization") and, if applicable, URL:<br/>
  Eclipse Foundation
- [x] Product Name, Version and download URL (if applicable):<br/>
  * [Exousia 3.0.0-M3](https://github.com/eclipse-ee4j/exousia/releases/tag/3.0.0-M3-RELEASE)
  * [Eclipse Glassfish 8.0.0-M5](https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/8.0.0-M5/glassfish-8.0.0-M5.zip) (JDK 21)
  * [Eclipse Glassfish 8.0.0-JDK17-M5](https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/8.0.0-JDK17-M5/glassfish-8.0.0-JDK17-M5.zip) (JDK 17)
- [x] Specification Name, Version and download URL:<br/>
  [Jakarta Authorization, 3.0](https://jakarta.ee/specifications/authorization/3.0/)
- [x] TCK Version, digital SHA-256 fingerprint and download URL:<br/>
  [Jakarta Authorization TCK 3.0](https://download.eclipse.org/security/jakartaee11/staged/eftl/jakarta-authorization-tck-3.0.0.zip), SHA-256: 70f2e15334cfc525fa3b2ab575a96bd06cde942302d45d12da040242ff969fe8
- [x] Public URL of TCK Results Summary:<br/>
  https://github.com/eclipse-ee4j/exousia/wiki/Jakarta-Authorization-3.0-TCK-Exousia-Results
- [x] Any Additional Specification Certification Requirements:<br/>
  None
- [x] Java runtime used to run the implementation:<br/>
  * openjdk version "21.0.2" 2024-01-16 OpenJDK Runtime Environment (build 21.0.2+13-58) OpenJDK 64-Bit Server VM (build 21.0.2+13-58, mixed mode, sharing)
  * openjdk version "17.0.2" 2022-01-18 OpenJDK Runtime Environment (build 17.0.2+8-86) OpenJDK 64-Bit Server VM (build 17.0.2+8-86, mixed mode, sharing)
- [x] Summary of the information for the certification environment, operating system, cloud, ...:<br/>
  Debian GNU/Linux 10 (buster)
- [x] By checking this box I acknowledge that the Organization I represent accepts the terms of the [EFTL](https://www.eclipse.org/legal/tck.php).
- [x] By checking this box I attest that all TCK requirements have been met, including any compatibility rules.

## Results

### JDK 21
```
SHA256_GF=4d111123131615c8caad32cb3ed1dcd0d2805f4a48f31d9127869a30e6e3b6a5
GF_download=https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/8.0.0-M5/glassfish-8.0.0-M5.zip
COORDINATES_AUTHORIZATION_API=artifactId=jakarta.authorization-api groupId=jakarta.authorization version=3.0.0
SHA256_EXOUSIA=3b722e8c2b7be639b7d0bdf16f0e11d6c481af289fa6ecc8914d9245d25bbecd
COORDINATES_EXOUSIA=artifactId=exousia groupId=org.glassfish.exousia version=3.0.0-M3
SHA256_TCK=70f2e15334cfc525fa3b2ab575a96bd06cde942302d45d12da040242ff969fe8
********************************************************************************
Completed running 53 tests.
Number of Tests Failed      = 
Number of Tests with Errors = 
********************************************************************************
JDK_VERSION=openjdk version "21.0.2" 2024-01-16 OpenJDK Runtime Environment (build 21.0.2+13-58) OpenJDK 64-Bit Server VM (build 21.0.2+13-58, mixed mode, sharing)
OS_DETAILS=PRETTY_NAME="Debian GNU/Linux 10 (buster)" NAME="Debian GNU/Linux" VERSION_ID="10" VERSION="10 (buster)" VERSION_CODENAME=buster ID=debian HOME_URL="https://www.debian.org/" SUPPORT_URL="https://www.debian.org/support" BUG_REPORT_URL="https://bugs.debian.org/"
```

### JDK 17
```
SHA256_GF=1700bd03d690f1e1fef15de0db4539681d2274664bb50e6f06b81a41fea7f682
GF_download=https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/8.0.0-JDK17-M5/glassfish-8.0.0-JDK17-M5.zip
COORDINATES_AUTHORIZATION_API=artifactId=jakarta.authorization-api groupId=jakarta.authorization version=3.0.0
SHA256_EXOUSIA=3b722e8c2b7be639b7d0bdf16f0e11d6c481af289fa6ecc8914d9245d25bbecd
COORDINATES_EXOUSIA=artifactId=exousia groupId=org.glassfish.exousia version=3.0.0-M3
SHA256_TCK=70f2e15334cfc525fa3b2ab575a96bd06cde942302d45d12da040242ff969fe8
********************************************************************************
Completed running 53 tests.
Number of Tests Failed      = 
Number of Tests with Errors = 
********************************************************************************
JDK_VERSION=openjdk version "17.0.2" 2022-01-18 OpenJDK Runtime Environment (build 17.0.2+8-86) OpenJDK 64-Bit Server VM (build 17.0.2+8-86, mixed mode, sharing)
OS_DETAILS=PRETTY_NAME="Debian GNU/Linux 10 (buster)" NAME="Debian GNU/Linux" VERSION_ID="10" VERSION="10 (buster)" VERSION_CODENAME=buster ID=debian HOME_URL="https://www.debian.org/" SUPPORT_URL="https://www.debian.org/support" BUG_REPORT_URL="https://bugs.debian.org/"
```