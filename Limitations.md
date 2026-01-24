# Limitations of hx2go
## DCE Modes
Go is a very strict language in nature, as such, hx2go may or may not decide to ignore your DCE options and decide to get rid of unused code paths anyway. This means that reflection isn't guarenteed to work if the field you are trying to fetch is unused.