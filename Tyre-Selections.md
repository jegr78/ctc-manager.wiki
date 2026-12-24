# Tyre selections

Each race uses either Racing or Sports tyres. Both offer Hard, Medium and Soft. Racing also offers
Intermediate and Wet automatically whenever Racing is selected; neither can be deselected or mandatory. Mandatory compounds may be
empty and otherwise must be dry members of the available selection. Sports requires the CTC 2027
rules profile and a frozen, explicitly defined One-Make entry with its concrete car. A category
with one member remains a category. Racing stays available for One-Makes.

Native race forms, the private pick wizard and management corrections enforce the same policy.
Select dry compounds from one family. The private wizard asks for mandatory tyres in the next step,
showing only the available dry compounds and None. The race form uses checkboxes: tick every tyre the
drivers may use, and leave **Mandatory Tyres** unticked when none is mandatory. **All racing tyres, none
mandatory** sets the usual case with one click. A line below states what is chosen. Mandatory choices
follow the available tyres at once, or through **Update mandatory choices** without JavaScript. Refresh
choices after changing a pool entry. An older text that is no known compound stays saved until you choose
tyres. Saving does not
publish settings. Lobby graphics show the actual family; custom lobby templates can use
`v.tyreFamily`, and settings templates can use `tyreFamily`. Existing compound-text variables retain
their saved strings. Withheld public fields remain withheld.

V37 widens typed available-tyre storage to 12 characters. Backup schema 15 restores both families
and all five Racing compounds, with entry permissions checked before wiping live data. Schemas 1
through 14 retain their original typed RS/RM/RH contract; historical native text such as `All` or
Intermediate/Wet remains compatible. Equivalent native selections preserve exact saved text and
fingerprints. The read-only audit reports known invalid settings without rewriting history.

