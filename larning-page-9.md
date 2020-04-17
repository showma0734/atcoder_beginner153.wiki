# 4/17

## Beginner 153

### 問A

* 問題: https://atcoder.jp/contests/abc153/tasks/abc153_a

* コード: https://github.com/showma0734/atcoder_beginner153/blob/master/A.rb

### 問B
* 問題: https://atcoder.jp/contests/abc153/tasks/abc153_b

* コード: https://github.com/showma0734/atcoder_beginner153/blob/master/B.rb


### 問C
* 問題: https://atcoder.jp/contests/abc153/tasks/abc153_c

* コード: https://github.com/showma0734/atcoder_beginner153/blob/master/C.rb

```
def valid?(n, k, h_arr)
  return false unless [n, k].all?{|obj| obj.is_a?(Integer)}
  return false unless h_arr.is_a?(Array)
  return false unless h_arr.all?{|obj| obj.is_a?(Integer)}
  return false if n < 1 || n > 2*10**5
  return false if k < 0 || k > 2*10**5
  return false if h_arr.any?{|num| num < 1 || num > 2*10**5}
  return false if n != h_arr.size
  true
end

def fennec(n, k, h_arr)
  return nil unless valid?(n, k, h_arr)
  return h_arr.sum if k == 0
  return 0 if n < k 
  h_arr = h_arr.sort.reverse
  h_arr = h_arr[k..-1]
  h_arr.sum
end

```
*kが0は合計、k > nのときは0にし、h_arrをsort.reverseさせたもののkぶんを省き[k..-1]までの配列につくりかえ、sumを出した。 

### 問D
* 問題: https://atcoder.jp/contests/abc153/tasks/abc153_d

* コード: https://github.com/showma0734/atcoder_beginner153/blob/master/D.rb

```
def valid?(h)
  return false unless h.is_a?(Integer)
  return false if h < 1 || h > 10**12
  true  
end

def caracal(h)
  return nil unless valid?(h)
  cnt = 0
  n = 1
  while h >= 1 
    cnt += n
    h /= 2
    n *= 2
  end
  cnt
end

```
* nに1を入れて置き、ループ文の中でnに2を掛け、hが1になるまでcntにnを足すことでクリア。

