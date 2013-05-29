# Archiver

This module introduces two new form types: 

*   Publishing Date 
*   Archiving Date 

These fields may be used to publish or archive the associated node based on the date entered in the field. Publishing means activating the node when the publishing date is reached. Archiving means moving the node to another place and optionally deactivate it when the archiving date is reached. 

Note that you will usually make these fields language independent. There's not much reason to give different dates in different languages, for the changes apply to the node, not the content. Publishing and archiving are performed once a day for all nodes. (In the current implementation, the first request each day triggers publication and archivation.) 

Publishing fields do not read form arguments. 

Form arguments for archiver: 

*   sup1: 1 -> deactivate node when archiving 
*   sup3: target node (name or id) 
*   sup4: "first" -> archive to the 1st subnode 

<< | [modules][1] | [Dynform][2] >>

 [1]: http://wiki.aquarius3.ch/pmwiki.php/Aquarius3/Existingmodules
 [2]: http://wiki.aquarius3.ch/pmwiki.php/Aquarius3/Dynform