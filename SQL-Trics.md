# SQL tricks

Often, nodes must be moved around in the tree based on some field's value. This page gives some examples. Remember to **regenerate the node** cache after such changes! Also, it is highly recommended to **backup the DB** before doing any of this. 

Many more examples can be found in the file doc/changes.sql where we note the conversion statements to upgrade the CMS. Just be aware that as you scroll down, they get more and more out of date. 



## Example 1

We have a parent node 'Archiv' (id 9) where the child nodes have a field 'pointing1' that points to a 'sendung'. For example: 

    'Moderne Brustkrebstherapie' (id 444) -> 'Medical Talk' (id 11)
     'Gelenkersatz an der Hand' (id 555) -> 'Medical Talk' (id 11)
     'Prévenir et guérir les escarres' (id 666) -> 'Pulsations' (id 22)
      ...
    

At the moment, our tree looks like this: 

    root
     +-Archiv (9)
     |  +-Moderne Brustkrebstherapie (444)
     |  +-Gelenkersatz an der Hand (555)
     |  +-Prévenir et guérir les escarres (666)
     +-Sendungen
        +-Medical Talk (11)
        +-Pulsations (22)
    

The child nodes must now be moved as childs to the node they point to. We want, for example, that node 444 is child of 11.The tree should look like this afterwards: 



    root
     +-Archiv (9)
     +-Sendungen
        +-Medical Talk (11)
        |  +-Moderne Brustkrebstherapie (444)
        |  +-Gelenkersatz an der Hand (555)
        +-Pulsations (22)
           +-Prévenir et guérir les escarres (666)
    

To solve this, we read out the 'pointing1' field and write its value in the 'parent_id' of the node: 



    UPDATE node
      JOIN content ON node.id=content.node_id 
      JOIN content_field ON content.id=content_field.content_id 
      JOIN content_field_value ON content_field.id=content_field_value.content_field_id
    SET node.parent_id = content_field_value.value
    WHERE node.parent_id = 9 
    AND content_field.name='pointing1';
    



## Example 2 - Replace rogue characters

When a text is copy&pasted into the CMS, it might contain characters not suitable for display. Of course, the proper action is to filter these out before they are saved to the DB, see lib/formtypes/rte.php for an example. But what about the characters that have already been written to the DB? 

In this example we will remove the ASCII BELL character, (Code 0x07) from all field values: 

    UPDATE content_field_value
    SET value=REPLACE(value, '', '')
    WHERE value LIKE '%%'
    

(You are likely to see a box where the offending character is placed) 



## Example 3 - Duplicate rows

Often some rows in the DB must be duplicated with some values changed. For example, we want to subscribe all newsletter recipients of 'Emacs tips&tricks' (111) to the newsletter 'Vi advocacy' (222). In the table newsletter_subscriptions we want to duplicate each entry that references the newsletter 111 and replace the id with 222 for the newly inserted id. Let's start with selecting the relevant fields and changing the id: 

    SELECT 222 as newsletter_id, address_id, subscription_date, active 
    FROM newsletter_subscription 
    WHERE newsletter_id = 111
    

Note the part '222 as newsletter_id' where we replace the old id with 222. Having controlled the output(!) we can insert the new entries as follows: 

    INSERT INTO newsletter_subscription (newsletter_id, address_id, subscription_date, active)
      SELECT 222 as newsletter_id, address_id, subscription_date, active
      FROM newsletter_subscription 
      WHERE newsletter_id = 111
    



## Example 4 - Display values for a node

To list all content field values for a node, do this: 

    select node.id, content.lg, cfv.name, cfv.value from node
    join content on node.id = content.node_id
    join content_field on content.id = content_field.content_id
    join content_field_value cfv on content_field.id = cfv.content_field_id
    where node.id = 637
    

This shows all the values that are stored for a node. Instead of displaying all fields for one node, we could display all fields with a certain name: 

    SELECT node.id, content.lg, cfv.name, cfv.value
    FROM node
    JOIN content ON node.id = content.node_id
    JOIN content_field cf ON content.id = cf.content_id
    JOIN content_field_value cfv ON cf.id = cfv.content_field_id
    WHERE cf.name = 'title' OR cf.name = 'urltitle'
    

This example lists the content of all fields named either 'title' or 'urltitle'.