## pluginSrmReport

cron run on following groups (jäsenjärjestöt) once a month:

`
SELECT * FROM groups
WHERE hide_in_member_view =0 
`

On each group, cron saves information on how many new members these groups have gained during the past month. Data is saved in table srmreporting.

Data is shown on screen in a table. User can choose which months to show.