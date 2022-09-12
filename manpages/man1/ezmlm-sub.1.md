# NAME

ezmlm-sub - manually add addresses to a mailing list

# SYNOPSIS

**ezmlm-sub** *dir* \[ *box**@***domain* ...* \]

# DESCRIPTION

**ezmlm-sub** adds each address *box**@***domain** to the mailing list
stored in *dir*.

If *box**@***domain** is already on the mailing list, **ezmlm-sub**
leaves it there.

**ezmlm-sub** converts *domain* to lowercase before adding
*box**@***domain** to the mailing list.

*box**@***domain** cannot be longer than 400 characters.

# SEE ALSO
[ezmlm-list(1)](https://github.com/mbhangui/ezmlm/wiki/ezmlm-list.1),
[ezmlm-manage(1)](https://github.com/mbhangui/ezmlm/wiki/ezmlm-manage.1),
[ezmlm-make(1)](https://github.com/mbhangui/ezmlm/wiki/ezmlm-make.1),
[ezmlm-send(1)](https://github.com/mbhangui/ezmlm/wiki/ezmlm-send.1),
[ezmlm-unsub(1)](https://github.com/mbhangui/ezmlm/wiki/ezmlm-unsub.1),
[ezmlm(5)](https://github.com/mbhangui/ezmlm/wiki/ezmlm.5),
