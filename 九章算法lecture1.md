[**VIDEO LINK**](https://www.youtube.com/watch?v=F5ZjoklkcqU&list=PLjGc2sH_G9pvBQTKVENVYr3lIIE0fYk4I&index=1)  
![GitHub](https://avatars2.githubusercontent.com/u/3265208?v=3&s=100 "GitHub,Social Coding")
### Implement strStr  
> **Function**: return the position of the first occurrence of the string target in string source, 
OR return -1 if the target is not part of the source.  
> **Notes**: typical string split algorithm: KMP(NOT take into consideration)  
> **Solution**: two layers loop(loop times of the outer loop: source.length - target.length + 1)  
  
``` java
class Solution {
    /**
     * Returns an index to the first occurrence of target in source,
     * or -1  if the target is not part of the source.
     * @param source string to be scanned.
     * @param target string containing the sequence of characters to match.
     */
    public int strStr(String source, String target) {
        //validation.
        if (source == null || target == null) {
            return -1;
        }
        int j = 0;
        int sourceLength = source.length();
        int targetLength = target.length();
        for (int i = 0; i < sourceLength - targetLength + 1; i++) {
            for (j = 0; j < targetLength; j++) {
                if (source.charAt(i + j) != target.charAt(j)) {
                    break;
                }
            }
            if (j == target.length()) {
                return i;
            }
        }
        return -1;
    }
}
```
  
### Interview preparation:  
<img src="https://github.com/guollong/Leetcode/blob/master/images/interview.png" alt="interview" title="interview" width="250" height="100" />  

### subset1: distinct integers  
> **Function**: Given a set of distinct integers, return all possible subsets.  
> **Example**:  
Input: S = [1,2,3]  
Output: [ [], [1], [1,2], [1,2,3], [1,3], [2], [2,3], [3] ]  
> **Solution analysis**: Permutations: recursive tree.  
<img src="https://github.com/guollong/Leetcode/blob/master/images/subset1.png" alt="subset" title="subset1" width="300" height="130" />  
  
``` java
public class Solution {
    /**
     * Returns subsets of the given array, using recursive method.
     * @param nums array.
     */
    public List<List<Integer>> subsets(int[] nums) {
        // could omit the generics behind "=". 
        List<List<Integer>> result = new ArrayList<>();
        
        // start from an empty list.
        List<Integer> initialList = new ArrayList<>();
        return subsetHelper(result, initialList, nums, 0);
    }
    /**
     * Returns subsets of the given array, based on the initial empty list, 
     * given array and the initial position.
     * @param result return the result which is a list of lists.
     * @param list the initial list.
     * @param nums given array.
     * @param pos the initial position which used to find subsets of the given string.
     */
    private List<List<Integer>> subsetHelper(List<List<Integer>> result, 
                                List<Integer> list, int[] nums, int pos){
        // use loop time to limit recursive time.
        result.add(new ArrayList<Integer>(list));
        for (int i = pos; i < nums.length; i++) {
            list.add(nums[i]);
            // add all subsets which begin with the list to the result.
            subsetHelper(result, list, nums, i + 1);
            list.remove(list.size() - 1);
        }
        return result;
    }
}
```

### subset2: duplicate integers  
> **Function**: Given a collection of integers that might contain duplicates, nums,
>  return all possible subsets.  
> **Example**:  
Input: S = [1,2,2]  
Output: [ [1], [1,2], [1,2,2], [2], [2,2], [] ]  
> **Solution analysis**: Permutations: recursive tree   
> Firstly sort the given array and then jump some loops which could cause duplicate.  
<img src="https://github.com/guollong/Leetcode/blob/master/images/subset2.png" alt="subset2" title="subset2" width="300" height="150" />   

``` java
public class Solution {
    /**
     * Returns subsets of the given array, using recursive method.
     * @param nums array.
     */
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        Arrays.sort(nums);

        // start from an empty list.
        List<Integer> initialList = new ArrayList<>();
        return subsetHelper(result, initialList, nums, 0);
    }
    /**
     * Returns subsets of the given array, based on the initial empty list, 
     * given array and the initial position.
     * @param result return the result which is a list of lists.
     * @param list the initial list.
     * @param nums given array.
     * @param pos the initial position which used to find subsets of the given string.
     */
    private List<List<Integer>> subsetHelper(List<List<Integer>> result, 
                                List<Integer> list, int[] nums, int pos){
        // use loop time to limit recursive time.
        result.add(new ArrayList<Integer>(list));
        for (int i = pos; i < nums.length; i++) {
            list.add(nums[i]);
            // add all subsets which begin with the list to the result.
            subsetHelper(result, list, nums, i + 1);
            list.remove(list.size() - 1);
            // ensure that the leaf nodes of the root are not duplicate.
            while (i < nums.length - 1 && nums[i + 1] == nums[i]) {
                i++;
            }
        }
        return result;
    }
}
``` 

### subset Extension problems  
<img src="https://github.com/guollong/Leetcode/blob/master/images/subsetExtension.png" alt="subsetExtension" title="subsetExtension" width="550" height="200" /> 