# FloMembers wiki

## Custom fields
* up to 12 custom fields (text / select) can be used
* fields' types added to custom_settings
* labels and dropdown values defined in custom_values
* values get saved in applications/tblmembers

## Groups
* only a super-admin or 1st level view can add members into groups

## Views
* currently either ordinary members can be given view rights or separate view users can be created

### Sports version
* membership in a suborganization is saved in table 'groups_members'
* _allowed_views keeps record of views that are available to the view that is logged in

## Helper files
* _summary.php counts how many views users there are