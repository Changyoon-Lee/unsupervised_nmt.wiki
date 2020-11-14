Welcome to the unsupervised_nmt wiki!
# 수정사항

#### dataset관련

- RuntimeError: CUDA out of memory.

  - [x] vocab size 20만개->5만개로 줄임

- C:\Users\YOON\torch151\undreamt\undreamt\data.py
  word, vec = file.readline().split(' ', 1)
  ValueError: not enough values to unpack (expected 2, got 1)
  line 164 

  - [x] mapped file 첫줄 50000 300 으로 수정

  

#### undreamt/train.py

- train.py line 337

```python
self.loss += loss.data[0]
->self.loss += loss.item()
```



---

> C:\Users\YOON\anaconda3\envs\torch151\lib\site-packages\torch\nn\_reduction.py:43: UserWarning: size_average and reduce args will be deprecated, please use reduction='sum' instead.

##### translator.py line 38

self.criterion = nn.NLLLoss(weight, size_average=False)
     -->   self.criterion = nn.NLLLoss(weight, reduction='sum')

---

> c:\Users\YOON\torch151\undreamt\undreamt\translator.py:59: UserWarning: volatile was removed and now has no effect. Use `with torch.no_grad():` instead

##### translator line 59

varids = self.device(Variable(torch.LongTensor(ids), requires_grad=False, volatile=not train))
->        with torch.no_grad():
            varids = torch.LongTensor(ids)

---

> Exception has occurred: RuntimeError Expected object of device type cuda but got device type cpu for argument #3 'index' in call to _th_index_select

##### train.py line 105 

device = device("cuda") if args.cuda else devices.cpu

---

>  gpu할당 오래된 방식 으로 되어있음 ex) tensor~.cuda()/ tensor.cpu()

translator.py, train.py, encoder.py, decoder.py 전반적으로 코드 수정(gpu에 초점 맞추어 수정하여 cpu는 동작 안할지도..)

devices.py 사용 안함 필요없음

---

> tensor unit8 dtype warning 발생 bool type으로 변경

##### translator.py line 70

​    mask = torch.cuda.BoolTensor(batch_size, max_length).fill_(0)