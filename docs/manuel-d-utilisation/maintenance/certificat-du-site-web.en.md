# Website certificate

The uHistorian site uses a secure connection (HTTPS) with a self-signed certificate, created on your server. Until this certificate is installed on a computer, the browser shows a warning, for example "Your connection is not private".

The certificate is installed only once on each Windows computer or iPhone. The [Dataview on iPhone](../visualisation/dataview-sur-iphone.md) application needs it too.

The sections of this page are as follows:

- [Getting the certificate](#getting-the-certificate)

- [Verifying the certificate](#verifying-the-certificate)

- [Installing the certificate in Windows](#installing-the-certificate-in-windows)

- [Installing the certificate on an iPhone](#installing-the-certificate-on-an-iphone)

- [Troubleshooting](#troubleshooting)

## Getting the certificate

The certificate is on the uHistorian server:

`/etc/ssl/uhistorian/uhistorian.crt`

If you do not have an account on the server, ask your administrator for the file and its thumbprint, then go to the verification.

Otherwise, open PowerShell on the computer and copy the file to the **Downloads** folder, replacing `<account>` and `<server>` with your account and the address of the server:

```powershell
scp "<account>@<server>:/etc/ssl/uhistorian/uhistorian.crt" "$env:USERPROFILE\Downloads"
```

!!! warning "Never copy the private key"

    The same folder contains the file `uhistorian.key`. It is the private key of the server: it must never leave it.

## Verifying the certificate

A certificate installed as a trusted authority is accepted by the whole computer. First make sure that it is the one from the server.

1.  On the computer, display the thumbprint of the file:

    ```powershell
    (Get-PfxCertificate "$env:USERPROFILE\Downloads\uhistorian.crt").Thumbprint
    ```

2.  On the server, display the thumbprint of the certificate, or ask the administrator for it:

    ```bash
    openssl x509 -in /etc/ssl/uhistorian/uhistorian.crt -noout -fingerprint -sha1
    ```

3.  Compare the two. They must be identical, ignoring the colons. Otherwise, do not install the certificate.

## Installing the certificate in Windows

You must be an administrator of the computer.

1.  Double-click `uhistorian.crt`, then click **Install Certificate**;

2.  Choose **Local Machine**, then **Next**;

3.  Choose **Place all certificates in the following store**, then **Browse**;

4.  Choose **Trusted Root Certification Authorities**, then finish the wizard;

5.  Close all the browser windows, then open the uHistorian site again. The warning should no longer appear.

!!! info "Firefox"

    Firefox may need its own import: in its settings, search for "certificates", click **View Certificates**, then import the file in the **Authorities** tab.

## Installing the certificate on an iPhone

First get and [verify the certificate](#verifying-the-certificate) on a computer.

1.  Send the file `uhistorian.crt` to the iPhone, for example as an email attachment, then open it on the iPhone;

2.  Open **Settings**, tap **Profile Downloaded**, then **Install**, and follow the instructions. Do it within 8 minutes: after that, the iPhone deletes the profile and you must open the file again;

3.  In **Settings**, open **General**, **About**, then **Certificate Trust Settings**;

4.  Under **Enable full trust for root certificates**, turn on the uHistorian certificate;

5.  Open the uHistorian site in Safari. No warning should appear.

!!! info

    The menu names may vary slightly with the iOS version. Apple describes these steps in [Install a profile](https://support.apple.com/en-us/102400) and [Trust a certificate](https://support.apple.com/en-us/102390).

## Troubleshooting

| Problem | Solution |
|---|---|
| "Permission denied" during the copy | Check the account and the password. If they are correct, ask the administrator for the file |
| The warning remains after the installation | Close the browser completely, then check that the certificate is in **Trusted Root Certification Authorities** |
| The warning remains with one address only | The certificate is valid only for the names and addresses written in it. To see them, open the file, **Details** tab, **Subject Alternative Name** field, and use one of them |
| On an iPhone, the warning remains or the application does not connect | Check that full trust is turned on for the certificate (steps 3 and 4) |
| The warning comes back on all computers | The certificate may have expired or been replaced. Get the new one and install it |

To add an address to the certificate or renew it, contact technical support.
