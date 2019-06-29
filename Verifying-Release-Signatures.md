# Overview

Microsoft Attack Surface Analyzer is built using Azure DevOps automated pipelines (formerly Visual Studio Online) using and incorporates the generation of a "hashes.txt" file with individual hashes for packaged files to use in validation of the same.  In order to ensure that the file hash values along with the release packages have not been somehow tampered with, an additional GPG based PKI signature has also been generated and appended into the "hashes.txt" file for each release.  Compromising the build process is highly unlikely and even administrative access to the Github project is backed by 2 factor authentication but it is always a good idea to use best security practices including validation.

As with all public key infrastructure based signing, the private signing key is kept secret and is used for the actual signing process.  The public key has a cryptographic mathematical relationship to the private key which can be used to verify the file(s) were signed by Microsoft which is the only entity with the private key.  Note the public key can also be validated to be issued to Microsoft which is not covered here.

This particular use of GPG for signing a text file is commonly referred to a clear sign and differs from the more standard method of signing binary files such as executables, installation files and other binaries.  The process for validation in any case is straight forward but there are differences.  You will need the signed hashes.txt file, the public key file, GPG signature verification tool and a SHA2 hashes generating tool to compare our hash values.

# General process

First you will need a GPG signing and verification tool.  You will then need to import the public key into the GPG software store.  Finally, you will validate the signature file.  Once you have validated the signature you may then verify each hash for the given release file you are trying to download using a conventional SHA hash tool.

Start by downloading the hashes.txt file from the list of assets under the selected Release.  The file is in a text or .txt format for ease in reading the hashes once you are ready to proceed with individual validation of hashes for files.  For signature verification you will need to rename or copy the hashes.txt file and change the extension i.e. hashes.txt.asc.

Next, download the public key file from here: [to be provided]

# Windows

## Signature verification

You may choose to download the GPG4Win tool from https://gpg4win.org or a similar tool.  When installing the GPG4Win tool, be sure to select to include the GPA tool for key management.  Once installed, run the GPA tool and use the import menu to add the public key file.

Open a Windows PowerShell command prompt and navigate to the download location for the hashes.txt.asc file.  Next type the command "gpg --verify hashes.txt.asc"  You should see the result as "gpg: Good signature...".  Note you may need to use the GPA tool to first set the trust level for the public key file previously imported before it will validate.  If so, select Edit Key Trust and set it to the appropriate level.  You may continue to get a warning unless you select the Ultimate trust option level temporarily after which you can remove the file and even the GPG4Win program as needed.

## SHA2 verification of individual hashes

Once the signature is verified you may have a much greater assurance that the individual hash values are generated as part of the legitimate build process from Microsoft.  Validation of any of the hash values may be performed using a tool such as MD5 SHA which is downloadable from https://md5-sha-checksum-utility.en.lo4d.com/download.  Using MD5-SHA checksum simply run the tool and browse to select the previously downloaded package file i.e. ASACli-Win10-140.2.0.166.zip which will automatically calculate the MD5, SHA1, SHA2 other similar hash values which you can use to compare against the values in the hashes.txt file.

# Linux

Download the files as described for the Windows section.  Open a bash command shell.  Run GPG --import [keyfile.asc].  Then simply run GPG --verify hashes.txt.asc.  If the signature verifies as Good you can then proceed to generate a hash for the individual zip or tar files you download and verify the values against those found in the hashes.txt file.

# If the Signature or Hashes Don't Verify

If for any reason, the verification is not valid, do not attempt the use the application files for that Release and do contact us to investigate by submitting an Issue with details.