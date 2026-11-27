# Changelog

## 0.4.3 -

- Add rp-jsonc-iter for walking in JSON-C objects
- Add rp\_jsonc\_path\_t for path when walking in JSON-C objects
- Add JSON pointer expression of rp\_jsonc\_path\_t
- Rewrite of rp\_jsonc\_expand for using rp\_jsonc\_iter\_alter
- Remove function rp\_jsonc\_path
- Add function rp\_jsonc\_path\_search for resolving JSON pointer (#9571)
- Add tool 'data2cstr' for producing a C string from data (#9580)
- Add tool 'info2skel' for producing binding skeleton from info description (#9579)
- Fix of rp\_curl\_content\_type\_is
- Change CHANGELOG encoding to markdown

## 0.4.2 - 2026-10-21

- Fix of issues reported by -fanalyze
- Improve compatibility with C++

## 0.4.1 - 2026-09-22

- Fix of memory allocation error in rp-curl (#9450)
- Add including multiple files or directories in $ref expander of JSON-C (#9447)
- Add expansion of yaml files (#9131)

## 0.4.0 - 2026-08-25

- Cleaning
- Add compilation warnings
- Add of tool yaml2json
- Fix license to MIT
- Add editorconfig setup
- Full refactor with API break of rp-curl API
- Add of tests using check library
- Add 'make analyze' to statically analyze code
- Fix serious bug in rp-base64
- Fix serious bug in rp-enum-map

## 0.3.1 - 2026-03-23

- Add escaping of $ using $$
- Tiny refactor of JSON expander
- Renaming of functions jconf\_... to rp\_conf\_...
- Add default JSON expander

## 0.3.0 - 2025-09-25

- Add macros for testing version
- Add string conversion to integer
- Allows getting json-c numbers from formatted strings

## 0.2.4 - 2025-06-10

- Remove dependency to libsystemd

## 0.2.3 - 2025-05-07

- Ensure empty string value when query parameter without value

## 0.2.2 - 2025-03-05

- Adaptation to Zephyr
- Added bit masks for log settings
- Static lib compiled with -fPIC

## 0.2.1 - 2024-10-30

- Fix buffer overflow in variable expansion

## 0.2.0 - 2024-10-22

- split in libraries: librp-utils-core, librp-utils-file, librp-utils-socket,
  librp-utils-json-c, librp-utils-yaml and librp-utils-curl, while keeping
  the whole in one big library for compatibility with librp-utils

## 0.1.5 - 2024-10-18

- Fix building when WITHOUT\_DIRENT is ON
- Added function `rp\_whichprog`
- Added escaping of $ and \ in variable expansion
- Added default variable values in expansions ${x-y} or ${x:-y}

## 0.1.4 - 2024-09-06

- fix of build scripts

## 0.1.3 - 2024-08-28

- add function to easily get a value after using rp\_unescape\_args

## 0.1.2 - 2024-08-23

- improvement of cmake conditional builds

## 0.1.1 - 2024-05-28

- rollback to json-c >= 0.13

## 0.1.0 - 2024-04-16

- explain that, for jsonc wrap/unwrap, I is for int64\_t
- add u and U indicators to jsonc wrap/unwrap
- depends on json-c >= 0.14
- removal of rp-jsonc-locator

## 0.0.9 - 2024-04-11

- more useable includes
- allow conditional compilation adapted to environment
- can build on top of musl
- rework and improved read of YAML files

## 0.0.8 - 2024-02-09

- improve usability of includes

## 0.0.7 - 2024-01-29

- correctly read quoted numbers, booleans or nulls

## 0.0.6 - 2023-09-06

- move rp-socket to sys

## 0.0.5 - 2023-03-22

- fix abstract socket length
