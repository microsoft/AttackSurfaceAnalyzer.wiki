# Overview

Microsoft Attack Surface Analyzer is build using Azure DevOps (formerly Visual Studio Online) using the automated pipelines feature and incorporates the generation of file hashes for packaged files to use in validation of the same.  In order to ensure that the file hashes along with the release packages have not been somehow tampered with, an additional GPG PKI based signature has also been generated and appended into the "hashes.txt" file for each release.  As with all public key infrastructure based signing, the private signing key is kept secret and is used for the actual signing process.  The public key which will be shared and has a mathematical relationship to the private key can be used to verify the file(s) were signed by Microsoft.

This particular use for signing a text file is commonly referred to a clear sign as it differs from the more standard method of signing binary files such as executables, installation files and other binaries.  The process for validation in any case is straight forward.

# General process

First you will need a GPG signing and verification tool.  You will then need to import the public key into the GPG software store.  Finally, you will validate the signature file.  Once you have validated the signature you may then verify each hash for the given release file you are trying to download and use using a conventional SHA hash tool.

Start by downloading the hashes.txt file from the list of assets under the selected Release.  The file is in a text or .txt format for ease in reading the hashes once you are ready to proceed with individual validation of files but for signature verification you will need to rename or copy the file and change the extension i.e. hashes.txt.asc.

Next, download the public key file from here: [to be provided]

# Windows

## Signature verification

You may choose to download the GPG4Win tool from https://gpg4win.org or a similar tool.  When installing the GPG4Win tool, be sure to select to include the GPA tool for key management.  Once installed, run the GPA tool and use the import menu to add the public key file.

Open a Windows PowerShell command prompt and navigate to the download location for the hashes.txt.asc file.  Next type the command "gpg --verify hashes.txt.asc"  You should see the result as "gpg: Good signature...".  Note you may need to use the GPA tool to first set the trust level for the public key file previously imported before it will validate.  If so, select Edit Key Trust and set it to the appropriate level.  You may continue to get a warning unless you select the Ultimate trust option level temporarily after which you can remove the file and even the GPG4Win program as needed.

## SHA2 verification of individual hashes

Once the signature is verified you may have a much greater assurance that the individual hash values are generated as part of the legitimate build process from Microsoft.  Validation of any of the hash values may be performed using a tool such as MD5 SHA which is downloadable from https://md5-sha-checksum-utility.en.lo4d.com/download.  Using MD5-SHA checksum simply run the tool and browse to select the previously downloaded package file i.e. ASACli-Win10-140.2.0.166.zip which will automatically calculate the MD5, SHA1, SHA2 other similar hash values which you can use to compare against the values in the hashes.txt file.