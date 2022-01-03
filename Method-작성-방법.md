# Method 주석 및 Docstring 
`Python` method or function 은 아래와 같은 방법으로 작성되는것을 원칙으로 한다. 

1. `Docstring` 작성 
 Docstring 의 목적은 함수의 핵심적인 기능을 요약해 설명하기 위함이며 또한  
 해당 함수 사용시 반드시 주의해야 하는 부분들에 대한 설명이 추가 된다.   
 Docstring 을 읽고 사용 유저는 해당 method 의 주요 기능을 이해 할 수 있어야 한다.  
 함수를 사용하기 위한 방법(Usage) 와 그리고 입력 Argument 또는 Parameter 등을 기재해야 하며 반환되는 변수에 대해 설명한다.    

      1.1 Description 작성   
      1.2 Usage 작성   
      1.3 Args or Params 작성   
      1.4 Returns 작성   

2. `한 줄 주석` 작성
 한 줄 주석의 목적은 Description에 소개된 기능 및 설명을 코드 수준에서 설명하기 위함이다.   
 한 줄 주석의 목적은 또한 사용자가 코드를 읽지 않고 한 줄 주석을 읽어 코드의 이해를 대신 하기 위함이다.   

 

### Example
```python
def pads(images, height, width, location='random'):
    """
    Description:
        입력된 여러장의 이미지에 zero-padding 을 수행해 지정된 크기로 (height, width)로 만듭니다.
        location argument 에 따라 중앙에 이미지를 놓고 주변부에 padding 을 수행 할 지 
        아니면 임의의 위치에 이미지를 놓고 padding 을 할 지 결정 할 수 있습니다.
        
    Usage:
        # usage 1
        imgs = pads(imgs, 256, 256, 'random')
        # usage 2
        imgs = pads(imgs, 256, 256, 'center')
    Args:
        images: ndarray, shape = (N, H, W, C) or (N, H, W)
        height: int, output array 의 height size
        width: int, output array 의 width size
        location:
            random: image 을 최종 출력 array random 한 위치에 둠
            center: image 을 최종 출력 array 중심에 둠
    Returns: imgs, ndarray, shape=(N, height, width, C) or (N, height, width)

    """
    if location == 'random':
        # 이미지를 최종 출력 이미지 위 랜덤한 위치에 둔 후 zero-padding 을 수행합니다. 
        seq = iaa.Sequential([
            iaa.PadToFixedSize(width=width, height=height)])
        imgs = seq(images=images)
    elif location == 'center':
        # 이미지를 최종 출력 이미지 위 중앙 위치에 둔 후 zero-padding 을 수행합니다. 
        imgs = []
        for image in images:
            assert len(image.shape) == 3, '이미지는 color 이미지여야 합니다.'
            img_h, img_w, img_ch = image.shape
            background = np.zeros((height, width, img_ch)).astype(int)

            # 이미지가 놓일 시작 위치를 찾습니다.
            h_gap = int((height - img_h) / 2)
            w_gap = int((width - img_w) / 2)
            
            # 이미지를 지정된 위치에 붙여 넣습니다. 
            background[h_gap:h_gap + img_h, w_gap:w_gap + img_w] = image
            
            imgs.append(background)
    else:
        raise NotImplementedError
    imgs = np.array(imgs)
    return imgs


```