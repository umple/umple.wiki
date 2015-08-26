# Introduction

Umpr consists of a simple interface for viewing Umple models and showcasing Umple's ability to import new models.

![http://i.imgur.com/pyJDueI.png](http://i.imgur.com/pyJDueI.png)

# Components

Umpr is split into two components: umpr.core and umpr.ui.

<dl>
<dt>[umpr.core](https://github.com/umple-ucosp/umpr.core)</a></dt>
<dd> Consists of all importing facilities, including repositories, resolution strategies, and workflows. </dd>
<dt>[umpr.ui](https://github.com/umple-ucosp/umpr.ui)</a></dt>
<dd> Consists of a web front-end with accessible links for downloading content and viewing models on UmpleOnline.</dd>
</dl>

## umpr.core

The current features of umpr.core include:
  * Importing of all Umple-supported model types available in [UmpleImportHandlerFactory](https://github.com/umple/Umple/blob/master/cruise.umple/src/UmpleImport_CodeHandlers.ump#L248)
  * Extensible support for the addition of new Repositories (see UmprCoreRepositories)
  * Verification of import models through Importer verification and Umple Model verification