<!--Guide-1-LM5-Setup/Step-1-Set-LM5-->

# step-1:&#x00A0; Set LM5 in your `.cshrc` file

> ### Reminder:
> &#x2217;&#x2217;&#x2217; Don't do **`Step-1`** alone<br>
> &emsp;&#x2192; To avoid data-loss, all GBDS users need to complete this step at the same time


#### 1.0&#x00A0; Connect to the VPN and authenticate using Cisco AnyConnect & the DUO app

#### 1.1&#x00A0; Log into a Linux workstation

#### 1.2&#x00A0; Open your `Home` folder

#### 1.3&#x00A0; Set file browser to show hidden files : `press ctrl h`


<table style="width:100%">
<tr>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide1/step1/file-browser-1.png" /></td>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide1/step1/file-browser-2-cshrc.png" /></td>
</tr>
<tr>
  <td><b>Figure 1:&#x00A0; (a)&#x00A0; Before <code>ctrl-h</code></b></td>
  <td><b>(b)&#x00A0; After <code>ctrl-h</code></b></td>
</tr>
</table>

<br>

#### 1.4&#x00A0; RIght-click `.cshrc` & open with a text-editor (gedit, emacs, etc)

<table style="width:100%">
<tr>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide1/step1/file-browser-3-cshrc.png" /></td>
</tr>
<tr>
  <td><b>Figure 2: Location of <code>.cshrc</code> run-command file</b></td>
</tr>
</table>

<br>

#### 1.5&#x00A0; Edit `.cshrc` as follows:

> * change <b><code>&#x2003; set LANDMARK4</code></b> to <b><code># set LANDMARK4</code></b>
> * change <b><code># set LANDMARK5</code></b> to <b><code>&#x2003; set LANDMARK5</code></b>

<table style="width:100%">
<tr>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide1/step1/edit-cshrc-1.png" /></td>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide1/step1/edit-cshrc-2.png" /></td>
</tr>
<tr>
  <td><b>Figure 3:&#x00A0; (a)&#x00A0; With <code>LANDMARK4</code>set</b></td>
  <td><b>(b)&#x00A0; With <code>LANDMARK5</code>set</b></td>
</tr>
</table>

<br>

#### 1.6&#x00A0; `ctrl h` again to re-hide hidden files

#### 1.7&#x00A0; Quit TurboVNC or other VNC viewer

<!-- ---------------------------------------------------------------------- -->
<br>
<hr>

[LM5 Setup][lm5-setup] &#x00A0;&#x2022;&#x00A0; [Home][home]

#### &#x21B3; Start Step-2 : [Reset VNC][step2]

[lm5-setup]: https://github.com/flsci/gbds-lm5-setup/wiki/LM5-Setup
[home]: https://github.com/flsci/gbds-lm5-setup/wiki
[step2]: https://github.com/flsci/gbds-lm5-setup/wiki/LM5-Setup:-Step-2

<br>

