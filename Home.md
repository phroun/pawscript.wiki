# PawScript Wiki

<img src="https://github.com/phroun/pawscript/wiki/images/PawScript-Dark.jpg" align="left" width="200" alt="PawScript Logo, kitten says pause" />

A modern, application-embeddable scripting language, with multi-threading, co-routines, and a clean scope.

**Submit Bug Reports or Feature Requests**

[github.com/phroun/pawscript/issues](https://github.com/phroun/pawscript/issues)

**Support the Project**

[ko-fi.com/jeffday](https://ko-fi.com/F2F61JR2B4)

------
# Documentation

## Syntax

[[Comments]], [[Chaining Operators]], [[Statements]], [[Brace Evaluation]], [[String Interpolation]]

[[Storage Operators]] ([[Assignment Operator]], [[Value Operator]], [[Indexed Accessor]], [[Named Accessor]]), [[Unpacking]]

## Super Commands

[[IMPORT]], [[REMOVE]], [[LIBRARY]], [[MODULE]], [[EXPORT]]

## Library

### Decisions & Flow Control — cmp::, core::, flow::, macros::

  [[cmp::]] [[eq]], [[gt]], [[gte]], [[lt]], [[lte]], [[neq]]

  [[core::]] [[bubble]], [[bubble_orphans]], [[false]], [[get_result]], [[get_status]], [[get_substatus]],
    [[if]], [[include]], [[ret]], [[set_result]], [[stack_trace]], [[true]]

  [[flow::]] [[for]], [[while]]

  [[macros::]] [[call]], [[command_ref]], [[macro]], [[macro_clear]], [[macro_delete]], [[macro_list]]

### System & IO — system::, io::, time::, files::

  [[io::]] [[#debug]], [[#err]], [[#in]], [[#io]], [[#out]], [[#random]], [[#stderr]], [[#stdin]], [[#stdio]], [[#stdout]],
    [[clear]], [[color]], [[cursor]], [[echo]], [[ord]], [[print]], [[read]], [[read_bytes]], [[rune]], [[write]],
    [[write_bytes]]

  [[os::]] [[#args]], [[argc]], [[argv]], [[exec]]

  [[time::]] [[datetime]], [[microtime]], [[msleep]]

  [[files::]] [[abs_path]], [[base_name]], [[close]], [[dir_name]], [[file]], [[file_exists]], [[file_ext]],
    [[file_info]], [[flush]], [[join_path]], [[list_dir]], [[mkdir]], [[rm]], [[rmdir]], [[seek]], [[tell]],
    [[truncate]]

### Math — basicmath::, bitwise::, math::

  [[basicmath::]] [[abs]], [[add]], [[ceil]], [[fdiv]], [[floor]], [[fmodulo]], [[fremainder]], [[idiv]], [[imodulo]],
    [[iremainder]], [[max]], [[min]], [[mul]], [[round]], [[sub]], [[trunc]]

  [[math::]] [[#e]], [[#ln2]], [[#phi]], [[#root2]], [[#root3]], [[#root5]], [[#tau]], [[atan2]], [[cos]], [[deg]], [[ln]],
    [[log]], [[log10]], [[pow]], [[rad]], [[sin]], [[tan]]

  [[bitwise::]] [[bitwise_and]], [[bitwise_not]], [[bitwise_or]], [[bitwise_rol]], [[bitwise_ror]],
    [[bitwise_shl]], [[bitwise_shr]], [[bitwise_xor]]

### Concurrency — channels:: coroutines::

  [[channels::]] [[channel]], [[channel_close]], [[channel_disconnect]], [[channel_opened]],
    [[channel_recv]], [[channel_send]], [[channel_subscribe]]

  [[coroutines::]] [[each]], [[generator]], [[pair]], [[random]], [[range]], [[resume]], [[rng]], [[suspend]],
    [[token_valid]], [[yield]]

  [[fibers::]] [[fiber]], [[fiber_bubble]], [[fiber_count]], [[fiber_id]], [[fiber_wait]],
    [[fiber_wait_all]]

### Data & Types — 

  [[strlist::]] [[append]], [[bytes]], [[compact]], [[concat]], [[contains]], [[ends_with]], [[index]], [[join]],
    [[keys]], [[lower]], [[match]], [[prepend]], [[regex_find]], [[regex_replace]], [[repeat]], [[replace]],
    [[slice]], [[sort]], [[split]], [[starts_with]], [[struct]], [[struct_def]], [[trim]], [[trim_end]],
    [[trim_start]], [[upper]]

  [[types::]] [[block]], [[bool]], [[float]], [[infer]], [[len]], [[list]], [[number]], [[string]], [[symbol]], [[type]]

### Debugging — debug::

  [[debug::]] [[bubble_dump]], [[bubble_orphans_dump]], [[debug_logging]], [[env_dump]],
    [[error_logging]], [[lib_dump]], [[log_print]], [[mem_stats]]
