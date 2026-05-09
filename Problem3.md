public class Problem3 {
public int mySqrt(int x) {
if (x < 2) {
return x;
}

        int l = 1;
        int r = x / 2;
        int res = 0;

        while (l <= r) {
            int m = l + (r - l) / 2;
            long square = (long) m * m;

            if (square == x) {
                return m;
            }

            if (square < x) {
                res = m;
                l = m + 1;
            } else {
                r = m - 1;
            }
        }

        return res;
    }
}