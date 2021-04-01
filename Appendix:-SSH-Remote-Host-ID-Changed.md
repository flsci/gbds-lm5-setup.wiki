<!--Appendix/SSH/Warning-Remote-Host-ID-Changed-->

### [ Appendix ] &#x00A0; [ SSH &#x00B7; Secure Shell protocol ]

<br>

## Warning: Remote Host ID Changed

<br>

> ### You may get this error the 1st time you **`ssh`** to the UTIG server after your remote computer gets updated to **`linux rh7`**:

<img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/ssh-keys-error.png" width="70%"/>

<br>

## Fix : Replace RSA Keys

<br>

### 1. Run `ssh-keygen` in your shell:

> * Use with option **`-R`** to remove all keys for a given host from the local **`known_hosts`** file
> * A new key will auto-generate next time you connect via **`ssh`**
> * **`ig-host`** is the computer name

```bash
ssh-keygen -R <ig-host>.ig.utexas.edu
```


### 2. Then connect to your remote host using `ssh`:

> * where **`ig-host`** is the computer name
> * and **`user-name`** is your unix account username (not eid)

```bash 
ssh <user-name>@<ig-host>.ig.utexas.edu
```


### 3. Type `yes` when asked if host should be trusted &#x00A0; > &#x00A0; `enter`


### 4. Enter your account password (not eid pw)

> * FYI - The password field stays blank when you type
> * Press **`enter`** when done
> * (sometimes takes 20–30 sec to process after password-entry)


<!-- ---------------------------------------------------------------------- -->
<br>
<hr>
<br>
