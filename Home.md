Welcome to the Metaphysics wiki!

### coordinate.getPlayers(int)
> 获取范围内的玩家
```
players = coordinate.getPlayers(256)
for k, v in pairs(players) do
    print("x="..v.x)
    print("y="..v.y)
    print("z="..v.z)
    print("name="..v.name)
    print("uuid="..v.uuid)
    print("viewVector.x="..v.viewVector.x)
    print("viewVector.y="..v.viewVector.y)
    print("viewVector.z="..v.viewVector.z)
    print("eyeHeight="..v.eyeHeight)
    print("pose="..v.pose)
end
```

### coordinate.getShips(int)
> 获取范围内的vs实体 范围(0-2500), 不会扫到 看不见天空 的目标，比如洞穴或者室内的目标
```
ships = coordinate.getShips(2500)
for k, v in pairs(players) do
    print("x="..v.x)
    print("y="..v.y)
    print("z="..v.z)
    print("id="..v.id)
    print("slug="..v.slug)
    print("dimension.x="..v.dimension)
    print("max_x"..v.max_x)
    print("max_y"..v.max_y)
    print("max_z"..v.max_z)
    print("min_x"..v.min_x)
    print("min_y"..v.min_y)
    print("min_z"..v.min_z)
end
```
### coordinate.getShipsAll(int)
> 和getShips一样，但这个方法不管目标是否能够看见天空。

### coordinate.getSelfDimensionType()
> 返回电脑所在的维度
```
dimension = coordinate.getSelfDimensionType()
print(dimension == "overworld") --主世界
print(dimension == "solar_system") --cosmic horizon的太空
```
### coordinate.getAbsoluteCoordinates()
> 返回电脑自身坐标
```
selfPos = coordinate.getAbsoluteCoordinates()
print("computerPos_x="..selfPos.x)
print("computerPos_y="..selfPos.y)
print("computerPos_z="..selfPos.z)
```

### coordinate.getBlock(x, y, z)
> 返回指定位置的方块命名空间
```
targetBlock = coordinate.getBlock(50, 66, 20)
print("block="..targetBlock)
```