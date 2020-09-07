
### someCount
```ts
function likeCountValue(it:number){
  return Number.isInteger(it)
}
```

### someValue
:any

### someProgressValue
```ts
//0 ~ someProgressTotal
function likeProgressValue(it:number){
  return Number.isInteger(it)
}
```

### someProgressTotal
```ts
function likeProgressValue(it:number){
  return Number.isInteger(it)
}
```

### somePercentage
```ts
// 0.0 ~ 100.0
function likePercentage(it:number){
  return it >= 0 || it <= 100
}
```

### someRatio
```ts
// 0.0 ~ 1.0
function likePercentage(it:number){
  return it >= 0 || it <= 1
}
```