Editor support generally consists of things like syntax highlighting, indentation-awareness, checkers, and at the most advanced, type-directed interactive editing assistance.

* Emacs mode: https://github.com/idris-hackers/idris-mode
* Vim mode: https://github.com/idris-hackers/idris-vim
   * Unicode symbols in vim: https://github.com/japesinator/vim-IdrisConceal
* Sublime: https://github.com/idris-hackers/idris-sublime
* Atom: https://github.com/idris-hackers/atom-language-idris
* Visual Studio Code: https://github.com/zjhmale/vscode-idris
* Spacemacs: https://github.com/syl20bnr/spacemacs/tree/master/layers/%2Blang/idris
<h3>Interactive Editing Commands </h3>
Interactive editing commands in different editors:
  <table border="1">
    <tr>
      <th bgcolor="#FFFF00" scope="col">&nbsp;</th>
      <th bgcolor="#FFFF00" scope="col">REPL</th>
      <th bgcolor="#FFFF00" scope="col">EMACS</th>
      <th bgcolor="#FFFF00" scope="col">ATOM</th>
      <th bgcolor="#FFFF00" scope="col">VIM</th>
    </tr>
    <tr>
      <td>Add definition </td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
      <td>Cntl-Alt-A</td>
      <td>LocalLeader&nbsp;d</td>
    </tr>
    <tr>
      <td>Case split </td>
      <td>&nbsp;</td>
      <td>C-c C-c</td>
      <td>Cntl-Alt-C</td>
      <td>LocalLeader&nbsp;c</td>
    </tr>
    <tr>
      <td>Documentation</td>
      <td>:doc</td>
      <td>C-c C-d d </td>
      <td>Cntl-Alt-D</td>
      <td>LocalLeader&nbsp;d</td>
    </tr>
    <tr>
      <td>Lift hole </td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
      <td>Cntl-Alt-L</td>
      <td>LocalLeader&nbsp;l</td>
    </tr>
    <tr>
      <td>Match</td>
      <td>&nbsp;</td>
      <td>C-c C-s</td>
      <td>Cntl-Alt-M</td>
      <td>LocalLeader&nbsp;mc</td>
    </tr>
    <tr>
      <td>Reload</td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
      <td>Cntl-Alt-R</td>
      <td>LocalLeader&nbsp;r</td>
    </tr>
    <tr>
      <td>Search</td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
      <td>Cntl-Alt-S</td>
      <td>LocalLeader&nbsp;p</td>
    </tr>
    <tr>
      <td>Type-check name </td>
      <td>:t</td>
      <td>C-c C-t</td>
      <td>Cntl-Alt-T</td>
      <td>LocalLeader&nbsp;t</td>
    </tr>
    <tr>
      <td>'with' block insertion </td>
      <td>&nbsp;</td>
      <td>C-c C-w</td>
      <td>Cntl-Alt-W</td>
      <td>LocalLeader&nbsp;w</td>
    </tr>
    <tr>
      <td>Attempt to solve hole </td>
      <td>&nbsp;</td>
      <td>C-c C-a</td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Extract a hole or provisional definition name to an explicit top level definition</td>
      <td>&nbsp;</td>
      <td>C-c C-e</td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Add missing pattern-match cases to an existing definition</td>
      <td>&nbsp;</td>
      <td>C-c C-m</td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
    </tr>
  </table>