`* ``cl_abap_context_info=>get_system_date( )```

`* ``DATA(lv_sy_datum) = cl_abap_context_info=>get_system_date( ).```
`* ``* SY-UZEIT```
`* ``DATA(lv_sy_uzeit) = cl_abap_context_info=>get_system_time( ).```
`* ``* SY-UNAME```
`* ``DATA(lv_sy_uname) = cl_abap_context_info=>get_user_technical_name( ).```
`* ``* Username```
`* ``DATA(lv_user_name) = cl_abap_context_info=>get_user_formatted_name( ).```
`* ``* User Description```
`* ``DATA(lv_user_desc) = cl_abap_context_info=>get_user_description( ).```
`* ``* SY-LANGU```
`* ``DATA(lv_sy_langu) = cl_abap_context_info=>get_user_language_abap_format( ).```
`* ``* ISO-Language```
`* ``DATA(lv_langu_iso) = cl_abap_context_info=>get_user_language_iso_format( ).```
`* ``* SY-ZONLO```
`* ``DATA(lv_sy_zonlo) = cl_abap_context_info=>get_user_time_zone( ).```
`* ``* System URL```
`* ``DATA(lv_system_url) = cl_abap_context_info=>get_system_url( ).```
`* ``* User Business Partner ID```
`* ``DATA(lv_user_bpid) = cl_abap_context_info=>get_user_business_partner_id( ).```
`* ``* User alias```
`* ``DATA(lv_user_alias) = cl_abap_context_info=>get_user_alias( ).`````


`* ``DATA: l_uuid_x16 TYPE sysuuid_x16.```
`* ``DATA: l_uuid_c22 TYPE sysuuid_c22.```
`* ``DATA: l_uuid_c26 TYPE sysuuid_c26.```
`* ``DATA: l_uuid_c32 TYPE sysuuid_c32.```
`*  `
`* ``TRY.```
`*     ``" verschiedene GUIDs / UUIDs erzeugen```
`*     ``l_uuid_x16 = cl_system_uuid=>create_uuid_x16_static( ).```
`*     ``l_uuid_c22 = cl_system_uuid=>create_uuid_c22_static( ).```
`*     ``l_uuid_c26 = cl_system_uuid=>create_uuid_c26_static( ).```
`*     ``l_uuid_c32 = cl_system_uuid=>create_uuid_c32_static( ).```
`*  `
`*   ``CATCH cx_uuid_error INTO DATA(e_text).```
`*     ``MESSAGE e_text->get_text( ) TYPE 'I'.```
`* ``ENDTRY.```