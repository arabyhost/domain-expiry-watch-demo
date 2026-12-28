# Domain Expiry Watch: demo

The GitHub app [Domain Expiry Watch](https://arabyhost.com/github/?lang=en) reads [`.github/domains.txt`](.github/domains.txt) and looks at the names in it once a day. One of them is a public test site whose certificate ended years ago, so the app opened an [issue](../../issues) about it. A member of a repository can comment `/domains` on an issue, and the app answers with a table of all dates.
