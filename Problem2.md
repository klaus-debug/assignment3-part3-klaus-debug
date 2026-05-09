public class Problem2 {
public int searchInsert(int[] A, int key) {
int l = 0;
int r = A.length - 1;

        while (l <= r) {
            int m = (l + r) / 2;

            if (A[m] == key) {
                return m;
            }

            if (A[m] < key) {
                l = m + 1;
            } else {
                r = m - 1;
            }
        }

        return l;
    }
}