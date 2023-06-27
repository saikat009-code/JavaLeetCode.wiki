## 


class Solution {
    public int divide(int dividend, int divisor) {
        int i, j, k;
        int max = Integer.MAX_VALUE, min = Integer.MIN_VALUE;

        if((divisor<0 && dividend >0) || (divisor>0 && dividend<0)){
            j = dividend/divisor;
            return j;
        } else if(divisor>0 && dividend>0){
            j = dividend/divisor;
            return j;
        } else if( divisor<0 && dividend<0){
            j=dividend/divisor;
            if(j==min){
                return max;
            } else{
                return j;
            }
            
        }

        return 0;

        
    }
}