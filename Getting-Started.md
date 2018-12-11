Under Construction...

# With Demos
- In Intellij, Open the text-demo project root directory and ensure the following:
    - Via File > Project Structure > SDKs | Kotlin SDK is listed.  
    ...see [Install Kotlin SDK](#install-kotlin-sdk)
    - Via File > Project Structure > Project | Project SDK is 1.8.  
    ...see [Download & Install OpenJDK](#download-&-install-openjdk-1.8)
- Import/link the Gradle project using custom task wrapper.  
...see [Import Gradle Project](#import-gradle-project)
- Run 'runJvm' gradle task.
- Follow any remaining setup instructions provided by build and re-run 'runJvm' gradle task.

### Install Kotlin SDK
1. Via File > Project Structure > SDKs...
2. Click the + icon.
3. Select Kotlin SDK.

### Download & Install OpenJDK 1.8
The Poly Forest team uses the Zulu distribution for development.
1.  [Download and install 1.8 for your platform](https://www.azul.com/downloads/zulu/).
2.  In Intellij, via File > Project Structure > SDKs...
3.  Click the + icon.
4.  Select JDK.
5.  In the file dialog, browse to select the root directory of your zulu OpenJDK installation.

### Import Gradle Project
TBD

## Troubleshooting
TBD