# Add

`!a my description bla refered in #1 and in the new issue #"title new issue" bla !s d `

➡️`!a` indicates that we have added one functionnality

➡️`#1` will be automatially detected as an already existing issue corresponding to this functionnality

➡️`#"title new issue"` will create a new issue with the provided title and replace the string with the correct number 

➡️`!s d ` will use the abbreviation to specify the status of the functionnality (space mandatory atm.)

By default the status of a task is set to todo

# Delete

`!d -3->-1`

➡️`!a` indicates that we want to delete tasks (based on their index)

➡️`-3->-1` indicates that we want to delete from the 3rd last index (included) to the last index (included)


# Modify

`!m_de -1 new description`

➡️`!m_de` indicates that we want to modify the description

➡️`-1` indicates that we want to modify the last task

➡️`new description` is the new description (no issue/status modif possible atm.)


`!m_da -1 !now`

➡️`!m_da` indicates that we want to modify the date

➡️`-1` indicates that we want to modify the last task

➡️`!now` will be interpreted as the current datetime. Alternative: `!dlast_c` datetime of the last commit


`!m_c -1 !last_c1`

➡️`!m_da` indicates that we want to modify the commit

➡️`-1` indicates that we want to modify the last task

➡️`!last_c1` indicates that we want replace it by the current commit (1 = previous commit before the current...)


`!m_s -1 d`

➡️`!m_s` indicates that we want to modify the status

➡️`-1` indicates that we want to modify the last task

➡️`d` indicates that the task is done


`!m_i -1 #1 #4`

➡️`!m_i` indicates that we want to modify the issues attached to the functionnality selected

➡️`-1` indicates that we want to modify the last task

➡️`#1 #4` indicates that the new issues referenced will be the issue 1 and 4


# Issue / bug

`!bug `

➡️`!bug ` indicates that there is a bug in the code but we don't know where : every functionnality is conidered as bugged

`!bug -3->-1`

➡️ sets the status to bug of the last 3 functionnalities (last included)