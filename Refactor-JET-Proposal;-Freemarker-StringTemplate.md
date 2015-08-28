# Introduction

JET has a lot of overhead created by using `char[]`, the interface is clunky, etc. 

# Proposal

* Replace JET with [FreeMarker](http://freemarker.org/)

## FreeMarker benefits

* Sensible Caching: http://freemarker.org/docs/pgui_config_templateloading.html
* Great [Documentation](http://freemarker.org/docs/index.html)
* Flexible language: http://freemarker.org/docs/dgui_template_overallstructure.html
* Actively developed: https://github.com/freemarker/freemarker

* JDT Code Formatter: https://ssscripting.wordpress.com/2009/06/10/how-to-use-the-eclipse-code-formatter-from-your-code/

## StringTemplate

[Link](http://www.stringtemplate.org/) [Wiki](https://theantlrguy.atlassian.net/wiki/display/ST4/StringTemplate+4+Wiki+Home)

* Does not have caching, would need to implement a caching mechanism (probably use [Guava's Cache](http://google.github.io/guava/releases/18.0/api/docs/com/google/common/cache/package-summary.html#package_description)
* **Completely** separate model and controller
