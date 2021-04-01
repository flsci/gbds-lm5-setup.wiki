<!--Guide-1-LM5-Setup/Step-2-Reset-VNC-->

# step-2:&#x00A0; Reset VNC


#### 2.0&#x00A0; Open `Terminal` or `Command-Prompt` from your home computer

#### 2.1&#x00A0; Connect to the UTIG remote server using `ssh`:

> * where **`ig-host`** is the computer name
> * and **`user-name`** is your unix account username (not eid)
 
```bash
ssh <user-name>@<ig-host>.ig.utexas.edu
```

<br>

#### 2.2&#x00A0; Enter your unix account password (not eid pw)

> * The password field stays blank when you type
> * Press **`enter`** when done
> * Sometimes takes 20–30 sec to process after password-entry

<br>

#### 2.3&#x00A0; List your acitve `vncserver` sessions:

```bash
vncserver -list

```

```bash
# EXAMPLE OUTPUT #

TurboVNC sessions:

X DISPLAY #  PROCESS ID
:1           16000
:2           4079

```

<br>

#### 2.4&#x00A0; Kill `vncserver` sessions:

> * Repeat as needed to kill all sessions
> * Use the display number(s) from previous step (2.3) &nbsp;&#x2192;&nbsp; including the `:`
> * &#x2217;&#x2217;&#x2217; If connected to multiple computers, do this for all of them &#x2217;&#x2217;&#x2217;  

```bash
vncserver -kill :<display-number>
```

<br>

#### 2.5&#x00A0; Close UTIG server connection : `press ctrl d`

> * Or type **`logout`** and press **`enter`**
> * Then type **`exit`** to close the terminal session
> * Open a fresh terminal window for later

```bash
# EXAMPLE OUTPUT #

ig-123456.ig.utexas.edu 363% logout
Connection to ig-123456.ig.utexas.edu closed.
➜  ~

```
<!--
<blockquote>
<details><summary><b>&#xFF0A;video : Watch steps 2.0–2.5</b></summary>

![](https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide1/step2/set-vnc-1-kill.gif)

</details>
</blockquote>
-->
<br>

#### 2.6&#x00A0; Open new terminal window & Connect to UTIG server:

> * where **`ig-host`** is the computer name
> * and **`user-name`** is your unix account username (not eid)

```bash
ssh <user-name>@<ig-host>.ig.utexas.edu

```

#### 2.7&#x00A0; Start the VNC server:

```bash
vncserver

```

#### 2.8&#x00A0; Close UTIG server connection : `press ctrl d`

> * Or type **`logout`** and press **`enter`**
> * Then type **`exit`** to close the terminal window
> * Quit the terminal application

<!--
<blockquote>
<details><summary><b>&#xFF0A;video : Watch steps 2.6–2.8</b></summary>

![](https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide1/step2/set-vnc-2-fresh.gif)

</details>
</blockquote>
-->

<!-- ---------------------------------------------------------------------- -->
<br>
<hr>

[LM5 Setup][lm5-setup] &#x00A0;&#x2022;&#x00A0; [Home][home]

#### &#x21B3; Start Step-3 : [Verify LM5][step3]

[lm5-setup]: https://github.com/flsci/gbds-lm5-setup/wiki/LM5-Setup
[home]: https://github.com/flsci/gbds-lm5-setup/wiki
[step3]: https://github.com/flsci/gbds-lm5-setup/wiki/LM5-Setup:-Step-3

<br>
