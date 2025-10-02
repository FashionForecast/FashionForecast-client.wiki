
| 기본 선택 | 사용자 선택 |
| --- | --- | 
| <img width="300" height="310" alt="image" src="https://github.com/user-attachments/assets/86bd418c-e3d4-4b0f-8d2b-b7352d9fc245" /> | <img width="300" height="310" alt="image" src="https://github.com/user-attachments/assets/33f31dbb-806f-4e06-8402-5c4518353137" /> |

시계 UI는 시계 외형을 구성하는 UI와 외출시간 선택에 따라 범위가 달라지는 UI로 크게 두 가지 부분으로 구성되며 `svg` 태그를 이용해 구현했습니다.

## 시계 외형
| 외형 1 | 외형 2 | 외형 3 |
| --- | --- | --- | 
| <img width="300" height="310" alt="image" src="https://github.com/user-attachments/assets/17bc2c7f-921b-4120-961e-61adc0811dde" /> | <img width="300" height="310" alt="image" src="https://github.com/user-attachments/assets/a148b605-0094-42dc-955c-c4bdfe392ec7" /> | <img width="300" height="310" alt="image" src="https://github.com/user-attachments/assets/9085d7e3-9129-4a5f-a2d8-62eda32a3941" /> |

**외형 1**과 **외형 2**는 `circle` 태그의 stroke-dasharray와 stroke-dashoffset을 조정하여 모양을 만들어냈습니다.   

**외형 3**은 각 시간대가 하나의 영역을 차지할 수 있도록 `path` 태그를 이용하여 영역이 구분된 도넛 모양으로 만들었으며, 글자는 `text` 태그를 이용했습니다.

> 외형 1: `<circle />`   
> 외형 2: `<HourHand />`   
> 외형 3: `<HourSections />`   


## 외출시간 선택 범위




