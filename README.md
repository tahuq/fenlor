# fenlor

Clock page CLK2612230155C, published 2026-12-23 01:55 UTC.

fenlor is a small utility for school music teachers who manage a loan library of instruments, sheet music, and practice kits. It records who has which item, when it is due back, and what condition it was in on the last check, and it prints reminders that a teacher can hand to students or post beside the storage cupboard.

## Background

A school music department might own forty recorders, twelve violins, a set of cellos that rotate between students each term, and several boxes of sheet music that somehow never return to the shelf. Losing track of this stock is expensive, and chasing it by hand takes hours. fenlor keeps the list short and the status clear, so the teacher can spend the lesson teaching.

## Inventory

Each item has an identifier, a name, a category, a condition grade, and a location. Condition grades run from one to five, where five means ready for a concert and one means the item should be retired. Locations are free text, and most teachers use the name of a cupboard or a shelf number.

Add items with fenlor add. The command asks for the fields in order and suggests the next free identifier. Items can also be imported from a spreadsheet, and the import command reports any row that has a missing field so nothing is entered with a blank name.

## Loans

The lend command records an item going out to a student. It takes the item identifier, the student's class code, and a return date. The class code is used instead of a name so that the file can be shared with a colleague without exposing personal details. The return command clears the loan and asks for a condition grade, which updates the inventory.

Loans can be extended with the extend command. The tool keeps a count of extensions, and any loan that has been extended more than twice is flagged on the overdue report, so that a long borrowing period does not quietly become permanent.

## Reminders

The reminders command prints one line for each overdue loan, grouped by class. The output is short enough to read aloud in a registration period. A second format prints the same information as a card that can be tucked into a student's folder. Both formats are plain text and print on any machine.

## Condition checks

Every term, the teacher should check each instrument and update its grade. The check command walks through the inventory by location, so the teacher can work through one cupboard at a time. Items marked for repair are listed on a separate page with the date they were sent away and the date they returned.

## Music library

Sheet music is tracked in the same file, with a flag that marks it as a single copy or a set. Sets are shown with the number of parts they contain, so a missing violin part in a string quartet is obvious. The music report sorts pieces by composer and lists the pages that have been photocopied, which teachers use to decide when a new edition is needed.

## Limits

fenlor does not manage money. It does not track the cost of repairs or the value of instruments for insurance purposes, although the export command produces a list that a bursar can use for that. It also does not monitor practice time or grade students. Those tasks belong to other systems, and fenlor stays out of them on purpose.

## Privacy

Class codes are the only student identifiers the tool stores. Teachers who need to link a class code to a name should keep that list in a separate document. The reminders command never prints the name of a student, only the class code and the item.

## Exporting

The export command writes the inventory and the loan history to two separate files. Both use a simple column layout that opens cleanly in any spreadsheet. The history file is append only, so a term's records can be archived without losing anything from earlier years.
