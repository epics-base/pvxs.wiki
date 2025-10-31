# NTXCLI format

State: DRAFT

See https://github.com/epics-base/pvxs/issues/66

This page defines a format for rendering PVA Normative Types.

Design goals:

* Primary goal is human readability.
  * The target audience is an audience.
* Automatic parsability is a secondary goal.
  * Mostly to encourage uniformity
* Maintain a minimum set of formatting options.
  * Keep the testing matrix small
* Support NTypes in active use.

# Open questions

- [ ] What do to about extra / non-standard fields?
  - Ignore
  - Show as `key=value`?

# Basic format

A sequence of "events" (data update or disconnection).
Each line not beginning with a space starts a new event.
Lines beginning with a single space are continuations of the Value of the previous event.

Some examples:

```
2025/10/30_16:41:00.0000 some:pv 42.0 MAJOR

2025/10/30_16:42:00.0000#ab00 a:table MAJOR
 COL1 COL2        ANOTHER
    1   hi  "hello world"

2025/10/30_16:43:00.0000 some:pv 42.0 MAJOR

2025/10/30_16:43:00.0000 an:int:array MINOR 1 2 3 4
```

Lines may include the relevant PV name if events from more than one PV may be shown.


# special events

eg. "DISCONNECT" or "CONNECT" (with server info)

```
<TIME> [NAME] <EVENT> [DESC]
```

# NTs

## NTEnum

<TIME> [NAME] <CHOICE> (<INDEX>) [ALARM]

## NTScalar

```
<TIME> [NAME] <VALUE> [EGU] [ALARM]
```

## NTScalarArray

```
<TIME> [NAME] [ALARM] <VALUE ...>
```

## NTTable

```
<TIME> [NAME] [ALARM]
 <ROW1 ...>
 ...
 <ROWN ...>
```

Items in each row will be space separated.
Column may be right aligned based on the largest/longest item, up to 20 characters (uint64 in decimal).
Ragged rows to be filled with '😊'.

## Others

Values without specific handling will be rendered in Delta format.
If present, 'timeStamp' or 'alarm' will be rendered specially on the first line.

```
[TIME] [NAME] [ALARM]
 <Value>
```

# Primitive Values

Single values which contain non-printables or whitespace (String or NTEnum) will be quoted and escaped.
Other non-numeric values may be quoted.

If present, `display.form.choices` will be considered when formatting numeric values.

# Time format

Time format based on interval since first shown.  Always in system timezone.

< 1d

```
HH:MM:SS.FFFF[#UUUU]
```

< 29d

```
DD_HH:MM:SS.FFFF[#UUUU]
```

>= 29d

```
YYYY/MM/DD_HH:MM:SS.FFFF[#UUUU]
```

If timeStamp.userTag is present and marked, then it will be appended as signed hex after a '#'.
eg. "#A0" or "#-4C".

# Alarm format

If `severity=0`, then omit.

Otherwise, show `MINOR`, `MAJOR`, `INVALID` followed by AMSG if not empty.
