
 


  
### Interview preparation:  
![interview](https://github.com/guollong/Leetcode/blob/master/images/interview.png "interview")   

### subset1: distinct integers  
> **Function**: Given a set of distinct integers, return all possible subsets.  
> **Example**:  
Input: S = [1,2,3]  
Output: [ [], [1], [1,2], [1,2,3], [1,3], [2], [2,3], [3] ]  
> **Solution analysis**: Permutations: recursive tree.  
![subset1](https://github.com/guollong/Leetcode/blob/master/images/subset1.png "subset1")   
  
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
![subset2](https://github.com/guollong/Leetcode/blob/master/images/subset2.png "subset2")   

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
![subsetExtension](https://github.com/guollong/Leetcode/blob/master/images/subsetExtension.png "subsetExtension")  


