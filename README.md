# DMA SimpleGrid

DMA SimpleGrid ist eine Contao-Erweiterung für Grid-Layouts mit verschachtelbaren Wrapper-, Row- und Column-Inhaltselementen. Je nach Grid-Profil lassen sich Spaltenbreiten, Offsets, Push/Pull und zusätzliche CSS-Klassen einstellen.

## Voraussetzungen

- PHP `^8.3`
- Contao `^5.7`

## Installation

### Contao Manager

1. Im Contao Manager nach `dma/dma_simple_grid` suchen und auf **Hinzufügen** klicken.
2. Im Reiter **Pakete** auf **Änderungen anwenden** klicken.

### Kommandozeile

```sh
composer require dma/dma_simple_grid
```

## Einrichtung und Nutzung

1. Im Contao-Backend unter **Einstellungen → DMA SimpleGrid Einstellungen** den Grid-Typ wählen und die gewünschten Grid-Optionen aktivieren.
2. Das CSS des gewählten Grid-Systems im Projekt einbinden. Die Erweiterung liefert die passenden CSS-Klassen für das Markup.
3. In der Kategorie **DMA SimpleGrid** die zum Profil passenden Inhaltselemente anlegen und die gewünschten Inhalte darin verschachteln.

Die bisherigen Start-/Stop-Elemente für Inhalte und Formulare werden weiterhin unterstützt. Mit **Legacy-Elemente ausblenden** lassen sich die alten Inhaltselemente aus der Typauswahl ausblenden.

## Update auf Version 3

Bestehende Grid-Inhalte und Einstellungen können weiterverwendet werden. Eigene PHP-Templates für SimpleGrid müssen auf Twig portiert werden. Anschließend die portierten Template-Varianten im Backend erneut auswählen.

## Lizenz

LGPL-3.0 oder neuer.
