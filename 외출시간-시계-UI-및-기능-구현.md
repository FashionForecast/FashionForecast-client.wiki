
| 기본 선택 | 사용자 선택 |
| --- | --- | 
| <img width="300" height="310" alt="image" src="https://github.com/user-attachments/assets/86bd418c-e3d4-4b0f-8d2b-b7352d9fc245" /> | <img width="300" height="310" alt="image" src="https://github.com/user-attachments/assets/33f31dbb-806f-4e06-8402-5c4518353137" /> |

시계 UI는 svg 태그를 활용하여 다음 두 가지 요소로 구성됩니다.   
1. 시계의 외형을 담당하는 기본 UI   
2. 외출 시간 범위에 따라 동적으로 변경되는 선택 UI    

## 시계 외형 UI
| 외형 1 | 외형 2 | 외형 3 |
| --- | --- | --- | 
| <img width="300" height="310" alt="image" src="https://github.com/user-attachments/assets/17bc2c7f-921b-4120-961e-61adc0811dde" /> | <img width="300" height="310" alt="image" src="https://github.com/user-attachments/assets/a148b605-0094-42dc-955c-c4bdfe392ec7" /> | <img width="300" height="310" alt="image" src="https://github.com/user-attachments/assets/9085d7e3-9129-4a5f-a2d8-62eda32a3941" /> |

**외형 1**과 **외형 2**는 `circle` 태그의 stroke-dasharray와 stroke-dashoffset 속성을 조정하여 모양을 만들었습니다. 

**외형 3**은 각 시간대가 하나의 영역을 차지할 수 있도록 `path` 태그를 이용하여 영역이 구분된 도넛 모양으로 만들었으며, 글자는 `text` 태그를 이용했습니다.

> 외형 1: `<circle />`   
> 외형 2: `<HourHand />`   
> 외형 3: `<HourSections />`   


## 외출시간 선택 범위 UI
<img width="300" height="310" alt="image" src="https://github.com/user-attachments/assets/33f31dbb-806f-4e06-8402-5c4518353137" />

선택 범위는 `circle` 태그를 이용했고 내부의 점선은 `path` 태그를 이용했습니다.   

**선택 범위**의 모양은 시작 시간과 끝 시간 범위를 계산하여 `circle` 태그의 stroke-dasharray와 stroke-dashoffset 속성을 조정하여 만들었습니다.     
**내부 점선**은 시작 시간과 끝 시간을 이용해 `path` 태그 모양을 만들었습니다.

> `<TimeRange />`

## 드래그 선택 기능 구현

`pointerdown`, `pointermove`, `pointerup`와 `document.elementFromPoint(x, y)` 메서드를 이용해 구현했습니다.

<img width="300" height="310" alt="image" src="https://github.com/user-attachments/assets/64d8d856-ba63-41fc-afb1-aed02e54dd46" />

1. `pointerdown` 이벤트를 `<path />` 영역에 등록하여 시작 시간을 기록합니다.
2. `pointermove` 이벤트를 `<svg />` 영역에 등록하고 `elementFromPoint(x, y)` 메서드를 이용해 현재 어떤 영역 위에서 움직이고 있는지 찾습니다.
3. `pointerup` 이벤트를 window에 등록하여 사용자가 시계 영역 밖에서 드래그를 멈춰도 끝 시간이 정상적으로 기록되도록 합니다.


https://github.com/user-attachments/assets/4827b584-5bdb-4a06-9e45-7005cd6b3647








