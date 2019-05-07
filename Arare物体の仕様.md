# 言語側から使うプロパティ
```
'name': 'ボール',
'concept': ['ボール', '円'],
'shape': "circle",　
'value': "さかね",
```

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