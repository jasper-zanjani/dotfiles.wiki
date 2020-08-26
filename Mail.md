[biff]: #biff '```&#10;$ biff&#10;```&#10;Turn mail notifications on or off. With no arguments, `biff` indicates the current status&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 27'
[exim]: #exim '```&#10;$ exim&#10;```&#10;'
[mail]: #mail '```&#10;$ mail&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 222'
[mailmerge]: #mailmerge '```&#10;$ mailmerge&#10;```&#10;'
[mailq]: #mailq '```&#10;$ mailq&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 223'
[mailx]: #mailx '```&#10;$ mailx&#10;```&#10;'
[makemap]: #makemap '```&#10;$ makemap&#10;```&#10;Execute after making a change to the `sendmail` access database /etc/access'
[msmtp]: #msmtp '```&#10;$ msmtp&#10;```&#10;'
[newaliases]: #newaliases '```&#10;$ newaliases&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 602'
[pine]: #pine '```&#10;$ pine&#10;```&#10;"Program for Internet news and email", popular MUA during the 1990s which has since been replaced by Alpine'
[postalias]: #postalias '```&#10;$ postalias&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 224'
[postfix]: #postfix '```&#10;$ postfix&#10;```&#10;'
[postqueue]: #postqueue '```&#10;postqueue&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 224'
[qmail]: #qmail '```&#10;$ qmail&#10;```&#10;'
[sendmail]: #sendmail '```&#10;$ sendmail&#10;```&#10;'
[pine]: #pine "\"Program for Internet news and email\", popular MUA during the 1990s which has since been replaced by Alpine."

**[Mail](#mail)** 

[MDA]: #mail 'mail delivery agent (MDA)&#10;service that downloads email from an MTA, such as procmail and fetchmail&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 23'
[MTA]: #mail 'mail transfer agent (MTA)&#10;email server, such as sendmail, postfix, smail, and qmail&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 23'
[MUA]: #mail 'mail user agent (MUA)&#10;program that allows a user to view mail, such as mutt, pine, printmail, elm, mail, Thunderbird, Evolution, and Eudora&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 23'

[MDA][MDA] 
[MTA][MTA] 
[MUA][MUA]


- [biff][biff] 
- [exim][exim] 
- [mail][mail] 
- [mailmerge][mailmerge] 
- [mailq][mailq] 
- [mailx][mailx] 
- [makemap][makemap] 
- [msmtp][msmtp] 
- [newaliases][newaliases] 
- [newaliases][newaliases] 
- [postalias][postalias] 
- [postfix][postfix] 
- [postfix][postfix] 
- [postqueue][postqueue] 
- [qmail][qmail] 
- [qmail][qmail] 
- [sendmail][sendmail] 
- [sendmail][sendmail] 

### `mail`
**Mail User Agent (MUA)** which accepts interactive input using the `&` prompt
Check email of `$USER`
```sh
mail -u $USER
```
Send email to `$USER`
```sh
mail $USER
```
Send email from the command-line
Send email interactively
```sh
mail $ADDRESS
```
Send message via pipe 
```sh
echo 'message' | mail -s 'subject' recipient@domain.com
```
Send an email attachment from the command-line
```sh
mail -a /path/to/attachment
```
Send message via pipe
```sh
echo 'message' | mail -s 'subject' -a /path/to/attachment
```
### `mailmerge`
Mailmerge is a command-line Python program that provides a powerful way to send many customized emails by using Jinja2 templating. It is available from Fedora's repositories through `dnf` and is also available from PyPI. [[ref](https://opensource.com/article/19/8/sending-custom-emails-python "opensource.com: \"Sending custom emails with Python\"")]

Configuration file            | Description
:---                          | :---
$HOME/mailmerge_server.conf   | SMTP host configuration details
$HOME/mailmerge_database.csv  | custom data for each email, including email addresses of recipients. The email address to be used as test recipient (i.e. the user) is the first entry by convention.
$HOME/mailmerge_template.txt  | email's text with placeholder fields that will be replaced using data from mailmerge_database.csv

Review message to be sent to first recipient
This will display the message addressed to the first address specified in the recipient database in the terminal
```sh
mailmerge
```
Review every message to be sent
```sh
mailmerge --no-limit
```
Send test message to first recipient
```sh
mailmerge --no-dry-run
```
Send all emails
```sh
mailmerge --no-dry-run --no-limit
```
### `mailq`
Display the current mail queue on a Postfix server
### `mailstats`
Gather and display statistics about mail processed on a server running [ `sendmail` ](#sendmail)
### `msmtp`
<sup>[vitux.com](https://vitux.com/how-to-use-gmail-from-the-ubuntu-terminal-to-send-emails/ "How to use Gmail from the Ubuntu terminal to send emails")</sup>

~/.msmtprc

### `newaliases`
Refresh the mail system after a change to the [ /etc/aliases ](#configs) file; Must be run after making a change to email aliases on a server running [ `postfix` ](#postfix)
### `postqueue`
Cause mail queue to be processed on a Postfix server
```sh
postqueue -f
```
### `postsuper`
Delete all of the messages from the queue on a postfix server
```sh
postsuper -d
```
### `postfix`
Designed to replace Sendmail. 
- multiple processes with no particular parent/child relationship
Receives mail by two methods:
1. Local mail (sendmail)
2. Internet mail (SMTP)
Before mail is queued for delivery, it goes through a cleanup daemon, which can be configured to do header and body inspection using regex
`Qmgr` is the heart of postfix mail delivery; it maintains an active queue, which attempts delivery. It delivers mail using three methods:
1. Local inboxes
2. Internet (SMTP)
3. Piped to programs
### `qmail`
Mail Transfer Agent (MTA) designed as a drop-in replacement for Sendmail, notable for being the first to be "security-aware". Its various modular subcomponents run independently and are mutually untrustful. It uses SMTP to exchange messages with other MTAs. It was written by Dan Bernstein, a professor of mathematics famous for litigating against the US government with regard to export controls on encryption algorithms. Deprecated and removed from Arch repos in 2005. [[27](sources.md)]
### `sendmail`
Mail daemon once the de facto standard for accepting and redirecting mail on Linux distributions, long ago fallen into disuse. It was infamous for its difficulty to set up, with roots in ARPANET itself. [<sup>ref</sup>][Eckert]
### `ssmtp`
Installable client program [[25](sources.md)]

Configuration file                            | Description
:---                                          | :---
[/etc/ssmtp/ssmtp.conf](configs.md#etcssmtpssmtpconf) | Configuration file

Send {msg} to {recipient} from {user} at {host} using password {pw}
```sh
ssmtp -au recipient -ap pw user@host < msg
```
### `pine`
"Program for Internet news and email", a popular [MUA](# "\"mail user agent\", program that allows a user to view mail, such as mutt, pine, printmail, elm, mail, Thunderbird, Evolution, and Eudora") during the 1990s which has since been superceded by Alpine.


