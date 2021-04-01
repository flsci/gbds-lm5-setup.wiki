<!--Home-->

# GBDS Landmark Update 2021

The **`gbds-lm5-setup`** wiki is a step-by-step guide for **GBDS staff** to update their Linux user accounts to Landmark DSG 10ep4 and start using the new software.

The pages are interactive, so links, images, and gifs are clickable. Note that some links navigate to pages in the guide & some navigate to external websites. Use the links listed in the sidebar on the right to navigate through the material. Click an image or gif to open the full-sized version in a new window or tab.

Please read the **`Guide-1`** instructions before starting the update process.

<h2></h2>

### Navigation<br ><sub>[ see sidebar right-of-page for main navigation ]</sub>

> #### [Guide-1 : LM5 Setup][guide-1]<br >[Guide-2 : DSG Guide][guide-2]<br >[Appendix][appendix]

[guide-1]: https://github.com/flsci/gbds-lm5-setup/wiki/LM5-Setup
[guide-2]: https://github.com/flsci/gbds-lm5-setup/wiki/DSG-Guide
[appendix]: https://github.com/flsci/gbds-lm5-setup/wiki/Appendix

<h2></h2>

### Reminder
> #### &#x2217;&#x2217;&#x2217; Don't start `Guide-2` until `Guide-1` is complete –and– `LM5` is verified
> &#x2003;&#x2192; To avoid data-loss, all GBDS users need to complete **`Guide-1`** before anyone can use **`LM5`**

<br>

## Environment

### Deployed

> ![Linux](https://img.shields.io/badge/platform-rhel%206*%20|%20rhel%207-orange?style=flat-square&logo=red-hat)
> ![OpenWorks](https://img.shields.io/badge/OpenWorks-5000.10.6.0-419B59?style=flat-square)
> ![DecisionSpace](https://img.shields.io/badge/DecisionSpace-10ep.4.03-8FC965?style=flat-square)
<br><sup>&#xFF0A; rhel 6 is being phased out, but is still available in limited capacity

### Deprecated

> #### Maintenance has expired for these applications, and UT ISO no longer supports them:
> 
> * DecisionSpace 10ep.0.05
> * OpenWorks 5000.10.2.0
> * Red Hat Enterprise Linux v6 (in-progress)


### RH7 Lockscreen vs Login Page

> #### Hit `enter` from the lockscreen to show the login fields:

<table style="width:100%">
<tr>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/rh7-lockscreen-1.png"/></td>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/rh7-lockscreen-2.png"/></td>
</tr>
<tr>
  <td><b>rh7 Lockscreen</b></td>
  <td><b>rh7 Login page</b></td>
</tr>
</table>

<br>


## Abbreviations + Shorthand

<table style="width:100%">
  <tr>
    <td><b>10ep.x.xx</b></td>
    <td>DecisionSpace version number</td>
  </tr>
  <tr>
    <td><b>10ep</b></td>
    <td>the version being deprecated (10ep.0.05)<br /><sub>i.e. "Landmark4" , "lm4"</sub></td>
  </tr>
  <tr>
    <td><b>10ep4</b></td>
    <td>the version being deployed (10ep.4.03)<br /><sub>i.e. "Landmark5" , "lm5"</sub></td></td>
   </tr>
     <tr>
    <td><b>DSG</b></td>
    <td>DecisionSpace Geoscience<br /><sub>i.e. DecisionSpace (at some point Landmark added "Geoscience" to the name)</sub></td>
  </tr>
  <tr>
    <td><b>lm4, lm5</b></td>
    <td>Landmark4 & Landmark5<br /><sub>&#x2192; UTIG's internal naming convention for the deprecated & new versions, respectively</sub></td>
  </tr>
  <tr>
    <td><b>RHEL, rhel, rh</b></td>
    <td>Red Hat Enterprise Linux</td>
  </tr>
</table>

<br>

## License

[![LICENSE](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-AFAEAF?style=for-the-badge&logo=creative-commons)](https://creativecommons.org/licenses/by-nc/4.0/legalcode)

Content created by the [project owner](https://github.com/flsci) uses the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license. A copy of the license is available in the **`gbds-lm5-setup`** repository's [LICENSE](/LICENSE) file.

<br>

## Made With

<table>
<tr>
  <td><b>badges</b><br >&#x2023;&#x00A0;<a href="https://forthebadge.com/">For the Badge</a><br >&#x2023;&#x00A0;<a href="https://shields.io/">Shields IO</a><br >&#x2023;&#x00A0;<a href="https://simpleicons.org/">Simple Icons</a></td>
  <td><b>images</b><br >&#x2023;&#x00A0;<a href="https://www.ffmpeg.org/">ffmpeg</a><br >&#x2023;&#x00A0;<a href="https://imagemagick.org/index.php">ImageMagick</a><br >&#x2023;&#x00A0;<a href="https://tinypng.com/">TinyPNG</a></td>
  <td><b>text</b><br >&#x2023;&#x00A0;<a href="https://graphemica.com/">Graphemica</a><br >&#x2023;&#x00A0;<a href="https://macdown.uranusjr.com/">MacDown</a><br >&#x2023;&#x00A0;<a href="https://www.sublimetext.com/">SublimeText</a></td>
  <td><b>wiki page</b><br >&#x2023;&#x00A0;<a href="https://www.npmjs.com/package/github-wiki-sidebar">github-wiki-sidebar</a><br >&#x00A0;<br >&#x00A0;</td>
</tr>
</table>
