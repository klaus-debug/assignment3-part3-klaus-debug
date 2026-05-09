public class Problem5 {
public int search(int[] A, int key) {
int l = 0;
int r = A.length - 1;

        while (l <= r) {
            int m = l + (r - l) / 2;

            if (A[m] == key) {
                return m;
            }

            if (A[l] <= A[m]) {
                if (key >= A[l] && key < A[m]) {
                    r = m - 1;
                } else {
                    l = m + 1;
                }
            } else {
                if (key > A[m] && key <= A[r]) {
                    l = m + 1;
                } else {
                    r = m - 1;
                }
            }
        }

        return -1;
    }
}