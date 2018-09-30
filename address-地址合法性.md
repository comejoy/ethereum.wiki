### 地址检查项

|检查币种|是否检查checksum|是否检查大小写混合|是否检查too short|是否检查too long|是否检查16进制|
|--|--|--|--|--|--|
|eth|否|否|是|是|是|
|erc20|否|否|是|是|是|

### 地址校验说明
#### 移动端校验规则
1. 检查是否为0x开头的16进制字符串
1. 检查address长度是否为40个字符（不包含0x）

#### 服务端校验规则
1. 检查是否为0x开头的16进制字符串
1. 检查address长度是否为40个字符（不包含0x）
1. 默认将地址转为小写，避免对地址进行checksum
### ethereum地址规则
根据以太坊EIP-55规范，只要40个字符的16进制的地址均为有效的地址。

>In English, convert the address to hex, but if the ith digit is a letter (ie. it's one of abcdef) print it in uppercase if the 4*ith bit of the hash of the lowercase hexadecimal address is 1 otherwise print it in lowercase.

#### CODE
````
from ethereum import utils

def checksum_encode(addr): # Takes a 20-byte binary address as input
    o = ''
    v = utils.big_endian_to_int(utils.sha3(addr.hex()))
    for i, c in enumerate(addr.hex()):
        if c in '0123456789':
            o += c
        else:
            o += c.upper() if (v & (2**(255 - 4*i))) else c.lower()
    return '0x'+o

def test(addrstr):
    assert(addrstr == checksum_encode(bytes.fromhex(addrstr[2:])))

test('0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed')
test('0xfB6916095ca1df60bB79Ce92cE3Ea74c37c5d359')
test('0xdbF03B407c01E7cD3CBea99509d93f8DDDC8C6FB')
test('0xD1220A0cf47c7B9Be7A2E6BA89F429762e7b9aDb')
````

#### Benefits
> * Backwards compatible with many hex parsers that accept mixed case, allowing it to be easily introduced over time
> * Keeps the length at 40 characters
> * On average there will be 15 check bits per address, and the net probability that a randomly generated address if mistyped will accidentally pass a check is 0.0247%. This is a ~50x improvement over ICAP, but not as good as a 4-byte check code.

* 向后兼容16进制大小写混合，随着时间的推移很容易被推广应用
* 长度固定为40个字符
* 每个地址里会有15个校验bit，随机生成的地址由于输入错误通过的概率只有0.0247%，远远超过ICAP的50倍，可以忽略不计。

#### reference
* [[https://github.com/ethereum/EIPs/blob/master/EIPS/eip-55.md]]


