# NAME

ezmlm-reject - reject messages unsuitable for distribution

# SYNOPSIS

**ezmlm-reject** \[ **-cCsS** \]

# DESCRIPTION

**ezmlm-reject** reads a mail message from its standard input. It
rejects the message if it sees something it doesn't like.

# OPTIONS

**-c**  
(Default.) Commands are not permitted in the Subject line. A Subject
line consisting solely of HELP, SUBSCRIBE, or UNSUBSCRIBE is rejected.

**-C**  
Commands are permitted in the subject line.

**-s**  
(Default.) A nonempty Subject line is required.

**-S**  
A Subject line is not required.

# SEE ALSO
[ezmlm-send(1)](https://github.com/indimail/ezmlm/wiki/ezmlm-send.1),
qmail-command(8)
