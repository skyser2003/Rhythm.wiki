1. 양식

songName : 곡명(string)  
author : 작곡가명(string)  
difficulty : 난이도(int)

node = 마디,  
nodes = 마디 리스트

speed : 속도 배율.  일단 안 씀  
singleNotes : 싱글 노트  
 - x, y - 화면에서의 좌표(float)
 - z : float, 0.0 <= z < 1.0, 한 마디내에서의 위치를 나타낸다.
        z가 0.5면 그 마디의 정중앙에 있다는 뜻.

longNotes : 롱노트  
bezier : 베지어 커브의 점들이다.  
 - x, y - 싱글 노트와 같다
 - z : 나머진 싱글 노트와 같지만, 롱노트에서는 끝점이 다른 마디가 될 수 있기 때문에,
        최대 z 좌표 제한이 없다.  즉 0.0 <= z.

2. 샘플

```
{
    "header": {
        "songName": "sample",
        "author": "Seung Ho Jang",
        "difficulty": 3
    },
    "nodes": [
        {
            "speed": 1.0,
            "notes": {
                "singleNotes": [
                    {
                        "x": 1.0,
                        "y": 1.0,
                        "z": 0.25
                    },
                    {
                        "x": 0.0,
                        "y": 1.0,
                        "z": 0.25
                    },
                ],
                "longNotes": [
                    {
                        "bezier": [
                            {
                                "x": 1.0,
                                "y": 1.0,
                                "z": 1.0
                            },
                            {
                                "x": 5.0,
                                "y": 1.5,
                                "z": 2.0
                            },
                            {
                                "x": 1.5,
                                "y": 2.5,
                                "z": 2.0
                            }
                        ]
                    }
                ]
            }
        },
        {
            "speed": 2.0,
            "notes": {


            }
        }
    ]
}
```