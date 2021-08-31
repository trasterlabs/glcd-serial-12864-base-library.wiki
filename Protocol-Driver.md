# group `ST7567_Protocol_Driver` {#group___s_t7567___protocol___driver}

All the protocol parts for the ST7567 serial screen module.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

# group `ST7567_Protocol_set_start_line` {#group___s_t7567___protocol__set__start__line}

INSTRUCTION
---------
(2) Set Start Line
This instruction sets the line address of the Display Data RAM to determine the initial display line. The display data of the specified line address is displayed at the top row (COM0) of the LCD panel.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`init_set_start_line_instruction`](#group___s_t7567___protocol__set__start__line_1gae8ca53b7e739225fe014fa24553a544c)`(void)`            | Initiates the instruction "Set Start Line".
`public void `[`set_line_address_for_set_start_line_instruction`](#group___s_t7567___protocol__set__start__line_1ga580c26c8f1a1d5b0fdd618c90108a8a6)`(uint8_t line_address)`            | Adjust the line address for the instruction "Set Start Line".
`public void `[`send_set_start_line_instruction`](#group___s_t7567___protocol__set__start__line_1gaee7dc86731d037a68a772369c8797002)`(void)`            | Send the instruction "Set Start Line".

## Members

#### `public void `[`init_set_start_line_instruction`](#group___s_t7567___protocol__set__start__line_1gae8ca53b7e739225fe014fa24553a544c)`(void)` {#group___s_t7567___protocol__set__start__line_1gae8ca53b7e739225fe014fa24553a544c}

Initiates the instruction "Set Start Line".

#### `public void `[`set_line_address_for_set_start_line_instruction`](#group___s_t7567___protocol__set__start__line_1ga580c26c8f1a1d5b0fdd618c90108a8a6)`(uint8_t line_address)` {#group___s_t7567___protocol__set__start__line_1ga580c26c8f1a1d5b0fdd618c90108a8a6}

Adjust the line address for the instruction "Set Start Line".

#### Parameters
* `line_address` The specified line address. It must be from 0 to 63

#### `public void `[`send_set_start_line_instruction`](#group___s_t7567___protocol__set__start__line_1gaee7dc86731d037a68a772369c8797002)`(void)` {#group___s_t7567___protocol__set__start__line_1gaee7dc86731d037a68a772369c8797002}

Send the instruction "Set Start Line".

