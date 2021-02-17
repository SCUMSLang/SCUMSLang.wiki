# Integer to bit array where n. value is a StarCraft switch

## Algorithm

```
as long as n not 0
	if x greater 2^n-1 then
		set n. bit to true
		subtract 2^n from x

	reduce n by one
```

## Assumption

- UInt32 has 32 bits, so 32 trigger in sequence
- to get the information whether a 8. bit value at 0./8./16./24. is present we need 8 conditions
- to get the information whether a 16. bit value at 0./16. is present we need 16 conditions

## Example

x = 130; n = 8

### Result

```
8. bit = true
7-3. bit = false
2. bit = true
1. bit = false
```

## Question summary:

- Should I use these only 32 trigger in a state machine for every byte usage, or copy whereever needed?
- Should I separate a 32 bit value in 1 16 bit and in 2 8 bit for saving death counters?
- Should I combine the 8 bit/16 bit test conditions (8 or 16 conditions) into a new one and use switch?