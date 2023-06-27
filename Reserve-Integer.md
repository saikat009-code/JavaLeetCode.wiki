class Solution {
    public int reverse(int x) {

        

        long reserve = 0;
        while(x != 0){
            int rem = x % 10;
            reserve = reserve * 10 + rem;
            x /= 10;
        }

        if(reserve > Integer.MAX_VALUE || reserve<Integer.MIN_VALUE){
            return 0;
        }

        if(x < 0){
            return (int)(-1*reserve);
        } else {
            return (int)reserve;
        }
    }
}