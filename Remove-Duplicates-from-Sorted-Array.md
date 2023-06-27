class Solution {
    public int removeDuplicates(int[] nums) {
        int rd = 0;    
            for(int j=1; j<nums.length; j++){
                if(nums[rd] != nums[j]){
                    rd++;
                    nums[rd] = nums[j];
                }
            }

        return rd+1;
        

    }
}