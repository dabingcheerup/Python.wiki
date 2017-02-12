#LeetCode
##twoSum 01172017
###[List](http://www.runoob.com/python/python-lists.html)
Python 表达式 结果 描述  
len([1, 2, 3]) 3 长度  
[1, 2, 3] + [4, 5, 6] [1, 2, 3, 4, 5, 6] 组合  
['Hi!'] * 4   ['Hi!', 'Hi!', 'Hi!', 'Hi!'] 重复  
3 in [1, 2, 3] True 元素是否存在于列表中  
for x in [1, 2, 3]: print x, 1 2 3 迭代  
range(start,end)  从0开始 
##Hamming Distance 01182017
###[位运算](http://www.runoob.com/python/python-operators.html)
###[类型转换](http://www.runoob.com/python/python-numbers.html)
bin(x)  
**十进制转换为二进制  结果是字符串**     
###[str count方法](http://www.runoob.com/python/att-string-count.html)    
##Number complement 01192017
###[类型转换](http://www.cnblogs.com/pylemon/archive/2011/06/30/2093912.html)
常用的转换函数有:   
int(str, base)      ==> int  
bin(num)            ==> str   
oct(num)            ==> str   
hex(num)           ==> str  
int(str, base) 可以讲字符串转换为整型数,base为相应的进制 
base的范围是2~32 还可以为0,当base=0时,会自动尝试合适的进制 
base如果不给,缺省情况下会吧字符串向10进制转换, 
这时如果字符串中有字母则会抛出ValueError异常
###[字符串](http://www.cnblogs.com/hongten/p/hongten_python_string.html)(http://www.th7.cn/Program/Python/201602/768222.shtml)
####字符串的遍历
for x in str:  
for x in range(len(str)):  
str[x]是该索引x下的字符串元素  
####字符串的更新
print('Python 字符串不能改写。按字符串索引赋值会产生错误:')  
print('strI[0] = \'x\',这样就会产生错误啦')
##Fizz Buzz  01222017
###List
j is an empty list, but you're attempting to write to element [0] in the first iteration, which doesn't exist yet.Try the following instead, to add a new element to the end of the list:  
    python  
for l in i:  
j.append(l)    
###[Range](http://www.iplaypy.com/jinjie/range.html)
range()函数内只有一个参数，则表示会产生从0开始计数的整数列表：  
range(4)  
[0, 1, 2, 3] #python 返回值  
## Intersection of two array & ll
[list.remove(obj)](http://www.runoob.com/python3/python3-att-list-remove.html) 
##Third Maximum number
**Problem:** Given a non-empty array of integers, return the third maximum number in this array. If it does not exist, return the maximum number. The time complexity must be in O(n).    
**My idea:** 1.No the 3nd Max num, return max 2.Exist,return the 3nd max num. First, sort the list; Second, use a counter to find the 3nd max number  
**My solution**
##Merge Sorted Array##
**Problem:** Given two sorted integer arrays nums1 and nums2, merge nums2 into nums1 as one sorted array.   
Note:You may assume that nums1 has enough space (size that is greater or equal to m + n) to hold additional elements from nums2. The number of elements initialized in nums1 and nums2 are m and n respectively.   
**My idea:** 1. if nums1 is empty, modify nums1 to be nums2. code: nums1 = nums2 result: nums1 is not changed to be nums2   
2. if nums1 is not empty, then extend elements to nums1. code: num1.extend(nums2) result: element '0' exist in new nums1   
3. finally, sort nums1. 
**My solution**:
##Rotate Array##
**Problem:**Rotate an array of n elements to the right by k steps. For example, with n = 7 and k = 3, the array [1,2,3,4,5,6,7] is rotated to [5,6,7,1,2,3,4].    
Note: Try to come up as many solutions as you can, there are at least 3 different ways to solve this problem.    
**My idea:** extend last k elements to the beginning of the rest list.    
**My solution:** a = nums[:len(nums)-k] b = nums[len(nums)-k] r= a + b return r  error with input: [1,2]; 1 output: [1,2] expect output: [2,1]    
**Master:** n = len(nums)  nums[:] = nums[n-k:] + nums[:n-k]       
equals: k = k % len(nums)  nums[:] = nums[-k:] + nums[:-k]     
**key:** [截取的赋值](http://blog.csdn.net/rj03hou/article/details/5751573)     
The problem with Hint:Could you do it in-place with O(1) extra space?  And rtype: void Do not return anything, modify nums in-place instead. 意思直接在nums上操作
