# Welcome to the Javascript-semicolon-first-rule- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>


[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-rules-for-equal-to-operator-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-semicolon-second-rule-/wiki)
***

The rules of using semicolons in Javascript does not follow just one rule and should be learned, because its usage can evoke some trouble if not known.

There are exactly three rules which should be remembered. This repository observes the first. The other two can be found here:

* [Second rule](https://github.com/Incrementis/Javascript-semicolon-second-rule-/wiki)
* [Third Rule](https://github.com/Incrementis/Javascript-semicolon-third-rule-)

Javascript inserts internally semicolons. According to first rule:

1. Before a "**{**"
2. After newline(s)
3. End of the program input


## Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No Image was found!](https://github.com/Incrementis/Javascript-semicolon-first-rule-/blob/master/wiki_images/Figure1.jpg)

The core part is found in the file "**result.js**" and specifically in functions _**calculate**_ and _**changeSign**_.

Both functions are not seperated with a semicolon and _**calculate**_ uses no semicolon at all in its definition.

To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.