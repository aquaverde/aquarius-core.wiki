# Newsletter

The newsletter module uses the possibilities of the CMS to manage nodes and content. The module uses a predefined node as its *root* node. Below this root node there are n different newsletters. These nodes are a box two levels deep and the first box-level contains the respective editions of a newsletter. The editions itself can contain 1 to n blocks of text with a header plus an optional floating image on the right or left of the text as well as an optional link. 



    NEWSLETTER_ROOT_NODE (e.g. 235)
        |-- product newsletter (a box)
        |   |-- edition 1
        |   |   |-- block 1
        |   |   |-- block 2
        |   |   |-- ..
        |   |   `-- block n
        |   |-- edition 2
        |   |   |-- block 1
        |   |   |-- block 2
        |   |   |-- ..
        |   |   `-- block n
        |   `-- edition 3
        |   |   |-- block 1
        |   |   |-- block 2
        |   |   |-- ..
        |   |   `-- block n
        |-- company newsletter (a box)
        |   |-- edition 1
        |   |   |-- block 1
        |   |   |-- block 2
        |   |   |-- ..
        |   |   `-- block n
        `-- newsletter n
    

NEWSLETTER\_ROOT\_NODE must be defined in the newsletter.conf.php config file in the conf.d folder in the root directory. You must specify the node id of the designated newsletter root node as a number. 

The module has a smarty plugin *subscribe*. Together with newsletter_interfaces.tpl found in the frontent templates, it provides the interface to subscribe and unsubscribe to a newsletter. The different forms used in the backend are very crucial for the functioning of the whole process. **Newsletter Frontend** provides the "wordings" for the subscription and activation e-mails sent out and processed by the above mentionend elements. Also the **Newsletter** form contains some stuff that is sent out with e-mails, but mainly focuses on what is different for each newsletter. It is very important to note that there are some fileds that MUST be filled in, else errors might occur. E.g. if there is no sender e-mail filled in and someone tries to send out the newsletter, the php mail function will fail. **Newsletter Category** is used for the headers and maybe a special picture above the blocks, while **Newsletter Block** provides the interface for various entries. 

A graphical display of how the forms must be used: 



    Newsletter  Newsletter Frontend  *Basic*                 *Basic*
      Business   Newsletter           Newsletter Category  Newsletter Block
      Clients    Newsletter           Newsletter Category  Newsletter Block
      Other      Newsletter           Newsletter Category  Newsletter Block