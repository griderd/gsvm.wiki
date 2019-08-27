## If Statement
```C
if (x)
{
	// do something
}
// do stuff
```
```Assembly
cmp x, 0
je endif
; do something
endif:
	; do stuff
```
## If-Else Statement
```C
if (x)
	// do something
else
	// do something else
// do stuff
```
```Assembly
cmp x, 0
je somethingelse

something:
	; do something
	jmp endif

somethingelse:
	; do somethingelse
	
endif:
	; do stuff
```
## If-ElseIf-Else Statement
```C
if (x)
	// do something
else if (y)
	// do something else
// do stuff
```
```Assembly
cmp x, 0
je somethingelse

something:
	; do something
	jmp endif

somethingelse:
	cmp y, 0
	je endif
	; do somethingelse

endif:
	; do stuff
```
## While Loop
```C
while (x)
{
	// do something
}
// do stuff
```
```Assembly
loop:
	cmp x, 0
	jne endloop

something:
	; do something
	jmp loop
	
endloop:
	; do stuff
```	
## Do-While Loop
```C
do
{
	// do something
}
while (x)
```
```Assembly
something:
	; do something
	cmp x, 0
	jne something

; do stuff
```
# For Loop
```C
for (int i = 0; i < x; i++)
{
	// do something
}
// do stuff
```
EQUALS
```C
int x = 0;
while (i < x)
{
	// do something
	i++;
}
```
```Assembly
mov i, 0
loop:
	cmp i, x
	jge endloop	

something:
	; do something
	add i, 1
	jmp loop
	
endloop:
	; do stuff
```	