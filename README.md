# Dynamic C Library
## Usage

> At First , Use DynBuf_Init() To Initialize
> 
> If U Want To Concat String , use DynBuf_Join() for ANSI , DynBuf_Join_AnsiTowide() for unicode
> 
> if U want To Replace the old Value , with new value , use DynBuf_Assign() . If You Pass NULL String Value , it will zero out the string
> 
> Use DynBuf_Expand() To Expand The string capacity. DynBuf_Join() and DynBuf_Join_AnsiTowide() Does this Automatically.No need To manually call DynBuf_Expand()
> 
> use DynBuf_Free() To Release The buffer.
