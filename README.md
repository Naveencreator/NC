
import java.util.*;

class CRC1 {

    static int[] divide(int[] dividend, int[] divisor) {
        int[] rem = dividend.clone();

        for (int i = 0; i <= rem.length - divisor.length; i++) {
            if (rem[i] == 1) {
                for (int j = 0; j < divisor.length; j++) {
                    rem[i + j] = rem[i + j] ^ divisor[j];
                }
            }
        }
        return rem;
    }

    public static void main(String args[]) {

        Scanner s = new Scanner(System.in);

        System.out.println("Enter no of bits:");
        int n = s.nextInt();

        int[] data = new int[n];

        System.out.println("Enter data bits:");
        for (int i = 0; i < n; i++) {
            data[i] = s.nextInt();
        }

        System.out.println("Enter no of divisor bits:");
        int m = s.nextInt();

        int[] divisor = new int[m];

        System.out.println("Enter divisor bits:");
        for (int i = 0; i < m; i++) {
            divisor[i] = s.nextInt();
        }

        int len = n + m - 1;
        int[] dividend = new int[len];

        for (int i = 0; i < n; i++) {
            dividend[i] = data[i];
        }

        System.out.println("\nDividend after appending zeros:");
        for (int i = 0; i < len; i++) {
            System.out.print(dividend[i] + " ");
        }

        int[] remainder = divide(dividend, divisor);

        int[] codeword = new int[len];

        for (int i = 0; i < len; i++) {
            codeword[i] = dividend[i] ^ remainder[i];
        }

        System.out.println("\n\nCodeword after appending remainder:");
        for (int i = 0; i < len; i++) {
            System.out.print(codeword[i] + " ");
        }

        int[] received = new int[len];

        System.out.println("\n\nReceived CRC code:");
        for (int i = 0; i < len; i++) {
            received[i] = s.nextInt();
        }

        int[] receivedRemainder = divide(received, divisor);

        boolean error = false;

        for (int i = 0; i < receivedRemainder.length; i++) {
            if (receivedRemainder[i] != 0) {
                error = true;
                break;
            }
        }

        if (error) {
            System.out.println("ERROR!!!!!");
        } else {
            System.out.println("NO ERROR");
        }

        s.close();
    }
}
_________________________________


import java.util.Scanner;

public class SlidingWindowProtocol {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter the total number of frames: ");
        int totalFrames = scanner.nextInt();

        System.out.print("Enter the window size: ");
        int windowSize = scanner.nextInt();

        int base = 0;

        while (base < totalFrames) {

            int end = Math.min(base + windowSize, totalFrames);

            System.out.println("\n--- Current Window ---");

            // Send all frames in current window
            for (int i = base; i < end; i++) {
                System.out.println("Sending Frame " + i);
            }

            System.out.print(
                "Enter ACK for the last successfully received frame " +
                "(-1 for NACK/Timeout): "
            );

            int ack = scanner.nextInt();

            if (ack == -1) {

                // Retransmit current window
                System.out.println(
                    "NACK/Timeout received. Retransmitting current window."
                );

            } else if (ack >= base && ack < end) {

                // Slide the window
                System.out.println(
                    "ACK received for Frame " + ack +
                    ". Sliding the window."
                );

                base = ack + 1;

            } else {

                // Invalid ACK
                System.out.println(
                    "Invalid ACK. Retransmitting current window."
                );
            }
        }

        System.out.println("\nAll frames sent successfully!");

        scanner.close();
    }
}
_____________________

___

import java.util.Scanner;

public class B {

    private int D[];
    private int num;

    public static final int Max = 999;

    public B(int num) {
        this.num = num;
        D = new int[num + 1];
    }

    public void BE(int s, int A[][]) {

        for (int i = 1; i <= num; i++) {
            D[i] = Max;
        }

        D[s] = 0;

        // Relax all edges num-1 times
        for (int i = 1; i <= num - 1; i++) {
            for (int sn = 1; sn <= num; sn++) {
                for (int dn = 1; dn <= num; dn++) {

                    if (A[sn][dn] != Max && D[sn] != Max) {
                        if (D[dn] > D[sn] + A[sn][dn]) {
                            D[dn] = D[sn] + A[sn][dn];
                        }
                    }
                }
            }
        }

        // Check for negative-weight cycle
        for (int sn = 1; sn <= num; sn++) {
            for (int dn = 1; dn <= num; dn++) {

                if (A[sn][dn] != Max && D[sn] != Max) {
                    if (D[dn] > D[sn] + A[sn][dn]) {
                        System.out.println("Negative cycle");
                        return;
                    }
                }
            }
        }

        // Display shortest distances
        for (int v = 1; v <= num; v++) {
            System.out.println("Distance of source " + s +
                    " to " + v + " is " + D[v]);
        }
    }

    public static void main(String args[]) {

        Scanner input = new Scanner(System.in);

        System.out.println("Enter number of vertices:");
        int num = input.nextInt();

        int A[][] = new int[num + 1][num + 1];

        System.out.println("Enter adjacency matrix:");

        for (int sn = 1; sn <= num; sn++) {
            for (int dn = 1; dn <= num; dn++) {

                int weight = input.nextInt();

                if (sn == dn) {
                    A[sn][dn] = 0;
                } else if (weight == 0) {
                    A[sn][dn] = B.Max;
                } else {
                    A[sn][dn] = weight;
                }
            }
        }

        System.out.println("Enter source vertex:");
        int s = input.nextInt();

        if (s < 1 || s > num) {
            System.out.println("Invalid source vertex");
        } else {
            B bb = new B(num);
            bb.BE(s, A);
        }

        input.close();
    }
}
