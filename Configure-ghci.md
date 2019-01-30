### GHCi reads config files from the following locations:
1. ./.ghci
2. Depending on the OS:
    * Linux and macOS: $HOME/.ghc/ghci.conf
    * Windows: C:\Documents and Settings\<username>\Application Data/ghc/ghci.conf
3. $HOME/.ghci
If more than one of these is present, then GHCi will run them all, in the order given above.
[More info here](https://typeclasses.com/ghci/config#config-file-locations)

### Configure hoogle

```haskell
:def! search return . (":! hoogle --color " ++) 
:def! doc return . (":! hoogle --info " ++) 
```
[Hoogle in GHCi - Haskell from Scratch](https://www.youtube.com/watch?v=QpDQhGYPqkU&t=15s)