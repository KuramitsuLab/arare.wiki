# Arare 物体仕様

本ドキュメントは、ArareCode の bodies に列挙される物体プロパティの仕様をまとめたメモである。

```例
window.ArareCode = {
  bodies: [　// 世界にある物体の定義
    {
      'shape': "circle",  
      'concept': ['ボール', '円'],
      'name': 'ボール',
      'width': 100, 'height': 50,
      'position': { 'x': 500, 'y': 500 },
      'angle': 0.2 * Math.PI,
      'render': {     // 描画に関するパラメータ
        'fillStyle': 'rgba(11,11,11,0.1)',
        'strokeStyle': 'blue',
        'lineWidth': 10
      },
      'value': "さかね",
      'isSensor': false,
    },...
  ]
}
```

## 言語プロパティ

Arare 言語側から参照するためのプロパティ
Arare 言語では、物体は変数から参照できる。

### concept 物体のグループ的な名称

 - 例. `'concept': ['ボール', '円']`

### name 変数名

 - 例. `'name': 'ボール'`
 - `arare.vars['ボール']` で物体にアクセス可能になる

### value 値

 - 変数の値に相当する

## Matter.js の描画

### shape 物体の描画される形状

 - `"circle"` 円
 - `"rectangle"` 直方体
 - `"polygon"` 多角形

### position 物体の位置

 - `'position': { 'x': 500, 'y': 500 }`
 - 省略すると、表示されない

### width 横幅

 - `'width': 100`
 - 省略すると、50

### height 高さ

 - `'height': 100`
 - 形状(shape)によっては無視される
 - 省略すると、width と同じになる





# Matter.js から使うプロパティ
```
'width': 100, 'height': 50,
'position': { 'x': 500, 'y': 500 },
'angle': 0.2 * Math.PI,
'render': {
        'fillStyle': 'rgba(11,11,11,0.1)',
        'strokeStyle': 'blue',
        'lineWidth': 10
},
'velocity': { x: 1, y: -300 },
'isSensor': false,
```

# Arare拡張プロパティ

## move 動きを指定する

- 'swing' 左右に動く
  * 'swing-width' 動く幅
- 'updown' 上下に動く
  * 'updown-height' 動く高さ

## Sprite
- 画像を指定する

```
render: {
     strokeStyle: '#ffffff',
     sprite: {
            texture: './img/box.png'
     }
}
```

## Sensor
後