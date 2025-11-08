# Single-number
class Solution(object):     def singleNumber(self, nums):         result = 0         for num in nums:             result ^= num  # XOR all elements         return result
