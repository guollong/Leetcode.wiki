
 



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


