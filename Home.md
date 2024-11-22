Welcome to the Metaphysics wiki!
> coordinate.getPlayers(int)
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