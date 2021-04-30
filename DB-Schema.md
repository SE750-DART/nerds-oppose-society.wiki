# GameSchema

```
{
  gameCode: {
    type: String,
    unique: true
    required: true
  }
  settings: [SettingsSchema],
  setups: [String],
  punchlines: [String],
  
}
```

## SettingsSchema

```
{
  roundLimit: Number,
  blankCards: Boolean,
}
```
