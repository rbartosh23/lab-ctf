# Login investigation

## Password-box attack

Write after each label. For "Input tested," copy exactly what you typed in the password box. For "First flag," copy the whole `CTF{...}` message, including the braces.

Input tested: ' OR '1'='1

Why it worked: The code glues my password into the SQL string between quotes. Typing ' OR '1'='1 closed the password quote early and added OR '1'='1', a condition that is always true, so the WHERE clause matched bob's row without the real password.

First flag: CTF{single_quotes_are_a_skeleton_key}

## Admin attack

Paste just the username on the empty line between the triple backticks.

```text
admin'--
```

Why it worked: The username is pasted into the query the same way. admin' ends the username value and -- turns the rest of the line (the AND password check) into an ignored comment, so only the username had to match.

Admin flag: CTF{a_dash_dash_walked_past_the_password}

## Repair

What changed in ctf_target.py, and why does it stop both attacks?
I changed the query to use ? placeholders and passed (username, password) as a second argument to db.execute. Now SQLite binds those values as plain text instead of pasting them into the SQL, so a quote or -- in the input is treated as literal characters in the password, not as SQL. Both injections just become wrong passwords and get rejected.