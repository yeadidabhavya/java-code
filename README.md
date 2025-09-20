import java.math.BigInteger;
import java.util.*;

public class ShamirSecretSharing {

    // Lagrange interpolation to compute f(0) = constant term
    static BigInteger lagrangeConstant(List<Point> points, int k) {
        BigInteger secret = BigInteger.ZERO;

        for (int i = 0; i < k; i++) {
            BigInteger xi = points.get(i).x;
            BigInteger yi = points.get(i).y;

            // Compute L_i(0)
            BigInteger numerator = BigInteger.ONE;
            BigInteger denominator = BigInteger.ONE;

            for (int j = 0; j < k; j++) {
                if (i == j) continue;
                BigInteger xj = points.get(j).x;

                numerator = numerator.multiply(xj.negate());          // (-xj)
                denominator = denominator.multiply(xi.subtract(xj));  // (xi - xj)
            }

            // Assume denominator divides numerator exactly:
            BigInteger Li = numerator.divide(denominator);

            secret = secret.add(yi.multiply(Li));
        }

        return secret;
    }

    // Helper class for (x, y) pair
    static class Point {
        BigInteger x;
        BigInteger y;
        Point(BigInteger x, BigInteger y) {
            this.x = x;
            this.y = y;
        }
    }

    public static void main(String[] args) {
        // ---------------- Testcase 1 ----------------
        int k1 = 3;
        List<Point> points1 = new ArrayList<>();
        points1.add(new Point(BigInteger.valueOf(1), new BigInteger("4", 10)));
        points1.add(new Point(BigInteger.valueOf(2), new BigInteger("111", 2)));  // base-2
        points1.add(new Point(BigInteger.valueOf(3), new BigInteger("12", 10)));
        points1.add(new Point(BigInteger.valueOf(6), new BigInteger("213", 4)));  // base-4

        BigInteger secret1 = lagrangeConstant(points1, k1);
        System.out.println("Secret (Testcase 1): " + secret1);

        // ---------------- Testcase 2 ----------------
        int k2 = 7;
        List<Point> points2 = new ArrayList<>();
        points2.add(new Point(BigInteger.valueOf(1), new BigInteger("13444211440455345511", 6)));
        points2.add(new Point(BigInteger.valueOf(2), new BigInteger("aed7015a346d635", 15)));
        points2.add(new Point(BigInteger.valueOf(3), new BigInteger("6aeeb69631c227c", 15)));
        points2.add(new Point(BigInteger.valueOf(4), new BigInteger("e1b5e05623d881f", 16)));
        points2.add(new Point(BigInteger.valueOf(5), new BigInteger("316034514573652620673", 8)));
        points2.add(new Point(BigInteger.valueOf(6), new BigInteger("2122212201122002221120200210011020220200", 3)));
        points2.add(new Point(BigInteger.valueOf(7), new BigInteger("20120221122211000100210021102001201112121", 3)));

        BigInteger secret2 = lagrangeConstant(points2, k2);
        System.out.println("Secret (Testcase 2): " + secret2);
    }
}
