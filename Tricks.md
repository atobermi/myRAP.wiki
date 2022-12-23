### Naming Convention Generate 

| **RAP Layer**          |  **Artefacts**           | **Artefact Names**                                       |     
|:---------------------- |:------------------------ |:-------------------------------------------------------- |
| **Business Object**    |                          |                                                          |                        
|                        |  **Data Model**          |  Data Definition Name:   **`ZRAP100_R_TravelTP_###`**    |
|                        |                          |  Alias Name:             **`Travel`**                    |   
|                        |  **Behavior**            |  Implementation Class:   **`ZRAP100_BP_TravelTP_###`**   |
|                        |                          |  Draft Table Name:       **`ZRAP100_DTRAV###`**          |
| **Service Projection** (BO Projection)  |         |  Name:                   **`ZRAP100_C_TravelTP_###`**    |   
| **Business Services**  |                          |                                                          |          
|                        |  **Service Definition**  |  Name:         **`ZRAP100_UI_Travel_###`**               |
|                        |  **Service Binding**     |  Name:         **`ZRAP100_UI_Travel_O4_###`**            |
|                        |                          |  Binding Type: **`OData V4 - UI`**                       |


ZMOB_R_?_TP  alias ?
ZMOB_BP_?_TP
?_DRFT
ZMOB_C_?_TP
ZMOB_UI_?
ZMOB_UI_?_04

  METHOD if_rap_query_provider~select.

    DATA lv_extnd_so TYPE abap_bool VALUE abap_true.
    DATA lt_additional_parameters TYPE if_dsh_type_ahead_processor=&gt;ty_s_additional_parameters.
    DATA table_ref TYPE REF TO cl_abap_tabledescr.
    DATA result_ref TYPE REF TO data.
    DATA lv_req TYPE if_dsh_type_ahead_processor=&gt;ty_type_ahead_request.
    DATA max_rows TYPE i.
    DATA dsh TYPE REF TO if_dsh_type_ahead_processor.
    DATA lt_sort_local TYPE abap_sortorder_tab.

    FIELD-SYMBOLS &lt;result&gt; TYPE STANDARD TABLE.

    IF io_request-&gt;is_data_requested( ).

      DATA(lv_top)     = io_request-&gt;get_paging( )-&gt;get_page_size( ).
      DATA(lv_skip)    = io_request-&gt;get_paging( )-&gt;get_offset( ).
      DATA(lt_fields)  = io_request-&gt;get_requested_elements( ).
      DATA(lt_sort)    = io_request-&gt;get_sort_elements( ).

      DATA(lt_filter_cond) = io_request-&gt;get_filter( )-&gt;get_as_ranges( ).

      lt_additional_parameters-field_values = CORRESPONDING #( lt_filter_cond MAPPING name = name params = range ).

      dsh = cl_dsh_type_ahead_processor=&gt;create_instance_for_shlp(
         i_search_help_name             = 'BUPAP'
         i_referenced_field_name        = 'PARTNER'
         i_additional_parameters        = lt_additional_parameters
         i_use_extended_select_options  = lv_extnd_so
         i_force_type_ahead             = abap_true   ).

      table_ref = dsh-&gt;get_result_descriptor( ).

      CREATE DATA result_ref TYPE HANDLE table_ref.
      ASSIGN result_ref-&gt;* TO &lt;result&gt;.

      dsh-&gt;get_type_ahead_values(
        EXPORTING i_type_ahead_request = lv_req
                  i_max_results        = max_rows
        IMPORTING e_type_ahead_values  = &lt;result&gt; ).

      lt_sort_local = CORRESPONDING #( lt_sort MAPPING name = element_name ).

      IF lt_sort_local IS NOT INITIAL.
        SORT &lt;result&gt; BY (lt_sort_local).
      ENDIF.

      io_response-&gt;set_total_number_of_records( lines( &lt;result&gt; ) ).

      IF lv_skip &gt; 0.
        DELETE &lt;result&gt; FROM 1 TO lv_skip.
      ENDIF.

      IF lv_top &gt; 0.
        DELETE &lt;result&gt; FROM lv_top + 1.
      ENDIF.

      io_response-&gt;set_data( &lt;result&gt; ).

    ENDIF.

  ENDMETHOD.