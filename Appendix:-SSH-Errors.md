<!--Appendix/SSH-->

<br>

<!--
## Secure Shell protocol

#### [Introduction](#intro) &#x00A0;&#x2022;&#x00A0; [Remote Connections](#remote) &#x00A0;&#x2022;&#x00A0; [Specific Cases<sup>&#xFF0A;</sup>](#specific)

<br> **&#xFF0A; Specific Cases :**-->

## Secure Shell protocol<br ><sub>[Getting Started](#start) &#x00A0;&#x2022;&#x00A0; [Remote Connections](#remote) &#x00A0;&#x2022;&#x00A0; [Specific Cases](#specific)</sub>

<br>

<!--
&#x2022;&#x00A0; <a href="https://github.com/flsci/PAGE/#ssh-keygen">Warning: Remote Host ID Changed</a> &#x2003;&#x2003; &#x2022;&#x00A0; <a href="https://github.com/flsci/PAGE/#subsection">Subsection</a>
<br>&#x2022;&#x00A0; <a href="https://github.com/flsci/PAGE/#subsection">Subsection</a> &#x2003;&#x2003; &#x2022;&#x00A0; <a href="https://github.com/flsci/PAGE/#subsection">Subsection</a>-->



<!-- ---------------------------------------------------------------------- -->
<!--<hr>
<br>-->

<!--
<a name="start"></a>
# Getting Started

<blockquote>
<h2>Command-Line basics</h2>
<details><summary>expand</summary>
wip
<!--Terms & Abbreviations
</details>
</blockquote>

<br>

<blockquote>
<h2>SSH basics</h2>
<details><summary>expand</summary>
wip
https://www.ssh.com/ssh/
</details>
</blockquote>

<br>

<a name="remote"></a>
# Remote Connections

<br>

<a name="specific"></a>
# Specific Cases

<br>

<!--
<a name="ssh-keygen"></a>
> ## Specify Port
>
> &#x00A0;

<br>
-->

<a name="ssh-keygen"></a>
> ## Warning: Remote Host ID Changed
>
> #### You may get this error the 1st time you **`ssh`** to the UTIG server after your remote computer gets updated to **`linux rh7`**:

<img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/ssh-keys-error.png" width="60%"/>

<br>


### 1. To fix, run `ssh-keygen` in your shell:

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

[Appendix][appendix] &#x00A0;&#x2022;&#x00A0; [Home][home]

[appendix]: https://github.com/flsci/gbds-lm5-setup/wiki/Appendix
[home]: https://github.com/flsci/gbds-lm5-setup/wiki

<br>
