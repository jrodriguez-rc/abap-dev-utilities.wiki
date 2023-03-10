# Summary
This functionality allows you to enable/disable by customizing developed features.

To create a switch just create an entry in view cluster (SM34) `ZADU_SWITCH`

<img width="482" alt="image" src="https://user-images.githubusercontent.com/56556686/224261224-5acf32c0-57d0-4d09-b32f-c510241aa931.png">

# Use
To use the switch just need to instantiate `zcl_adu_switch` using method `get` to get the specific switch, then call to method `is_active`

```abap
    IF zcl_adu_switch=>get( 'TEST' )->is_active( ).
      write( 'Switch TEST is enabled' ).
    ELSE.
      write( 'Switch TEST is disabled' ).
    ENDIF.
```

# Activation status
You can create a new switch and set the activation status:
* Disabled &#8594; The switch is disabled
* Enabled &#8594; The switch is enabled
* By user &#8594; The switch is enabled just for specified users
* Custom condition &#8594; This enabled status allows you to specify a custom class (with interface `ZIF_ADU_SWITCH_CONDITION`) to specify a custom activation condition

## Enabled by user
To activate the switch for users you need to set the activation status "Enabled by user" and include the usernames in the Users view cluster node:

<img width="502" alt="image" src="https://user-images.githubusercontent.com/56556686/224262589-b56136b2-ed48-4633-b892-20fcc813ddc8.png">

## Enabled by custom condition
To activate the switch with your own custom logic you need to set the activation status "Enabled by custom condition" and specify a class with the interface `ZIF_ADU_SWITCH_CONDITION`

![image](https://user-images.githubusercontent.com/56556686/224263308-66116ac9-6508-407f-9dcd-e2f520f3c2f4.png)

The method `zif_adu_switch_condition->is_active` will receive any data to help you with your own validations

```abap
INTERFACE zif_adu_switch_condition
  PUBLIC.

  METHODS is_active
    IMPORTING
      is_data_check TYPE any OPTIONAL
    RETURNING
      VALUE(result) TYPE abap_bool.

ENDINTERFACE.
```

### Example
An example could be a switch enabled only for purchase orders for a specific purchasing organization

```abap
CLASS zcl_switch_condition_test DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC .

  PUBLIC SECTION.
    INTERFACES zif_adu_switch_condition.

  PROTECTED SECTION.

  PRIVATE SECTION.

ENDCLASS.



CLASS zcl_switch_condition_test IMPLEMENTATION.


  METHOD zif_adu_switch_condition~is_active.

    DATA(purchase_order) = CORRESPONDING ekko( is_data_check ).

    result = xsdbool( purchase_order-ekorg = 'TEST' ).

  ENDMETHOD.


ENDCLASS.
```