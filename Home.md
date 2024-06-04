Welcome to the obsidian-canvas2document documentation!

This documentation is a work in progress and will be updated regularly. If you have any questions or suggestions, please feel free to contact me.

# Handling complex hierarchical canvas structures

Canvase can easily look like this, with a very deep hierarchy:

<img src="images/largehierarch_canv.png" alt="metaheader" width="400"/>

When converting canvases into documents, you have to keep an eye on that the output is a document, i.e. something linear, while the canvas have a 2-dimensional structure.This means that the hierarchy in the Canvas cannot be adopted 1: 1 in the document.Even with the depth of the hierarchy, you have to keep in mind that a document cannot be nested infinitely deep.Markdown allows 6 levels in Obsidian, i.e. the marking with a maximum of 6 '#' characters.

Canvas2document tries to adopt the hierarchy as well as possible by reading the hierarchy in the canvas and transferring it into a TOC structure in the document.The hierarchy is converted into the 6 levels of the Markdown as well as possible.But in the document is the end of 6 levels.Thus, the outline looks like this for the corresponding document, with sub -chapters up to level 6, everything that is deeper is also placed on level 6.This means that the deeper elements are not lost, but only on a level and the parent-child relationship is preserved.

<img src="images/largehierarch_toc.png" alt="metaheader" width="250"/>

## Multi references

multi references (child has multiple parents) is per default handled in way that only one of references is read, so that the child appears only once on one of its parents

## Circular references

to faq, c2d works in documenting  context, so bedenke, was Du an Struktur dort Wirklich haben möchtest. Es geht vor allem darum, die Elemente vollständig zu transferieren, dann ggf. Anpassung von Hand, mache Graph Strukturen ergeben keinen Sinn. 

# Generated files from the conversion process

The conversion creates a Markdown file called <Canvas-Name_Itifier>fromCanvas.md.This is always next to the output canvas in the file system. Temporary files, such as the card nodes converted into files, are stored in a directory called <Canvas-Name_>canvas2doc-data.

In the second step, in addition to canvas and the file from the 1st step, another file is created that contains the actual document structure.This file has the name <Canvas-Name_Idetifier>fromCanvas_<Identifier>_fromC2D.md.

<img src="images/dirstruct.png" alt="dirstruct" width="400"/>

# How to convert only a subpart of the canvas

There is not yet an accessible canvas api, so we cannot read the selection of nodes and other elements in the canvas.
In order to convert only one subset of elements, simply copy them to another canvas and use it to convert it.

<img src="images/copyparts.png" alt="copyparts" width="400"/>


# Efficient usage of the plugin

## Shortcuts

Wenn Du relativ oft mit Canvas-Konvertierung in einem Schreibprozess arbeitest, kann es sinnvoll sein, die beiden Funktionen von Canvas2Document auf einen Hotkey (keyboard shortcut) zu legen:

  ![alt text](images/image.png)

## Commandr

Das wundervolle Commandr-Plugin ermöglicht es, diverse Funktionen von Core Obsidian und allen Plugins als klickbare Buttons oder Menü-Einträge an zahlreichen Stellen im Obsidian UI zu platzieren:


![alt text](images/commandr-menu.png)

![alt text](images/commandr-toolbar.png)


# _s INBOX
## obsi settings Optionen in docs
Multi appearance
filenames as level 1 headings

auch labels aid edges und groups

volles unreleased doc in changelog

## TOC
- [Handling complex hierarchical canvas structures](#handling-complex-hierarchical-canvas-structures)
  - [Multi references](#multi-references)
  - [Circular references](#circular-references)
- [Generated files from the conversion process](#generated-files-from-the-conversion-process)
- [How to convert only a subpart of the canvas](#how-to-convert-only-a-subpart-of-the-canvas)
- [Efficient usage of the plugin](#efficient-usage-of-the-plugin)
  - [Shortcuts](#shortcuts)
  - [Commandr](#commandr)
- [\_s INBOX](#_s-inbox)
  - [obsi settings Optionen in docs](#obsi-settings-optionen-in-docs)
  - [TOC](#toc)
