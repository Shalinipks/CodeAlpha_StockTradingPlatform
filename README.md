import java.util.Scanner;

class Stock {
    String name = "ABC Corp";
    double price = 100.0;
}

class User {
    int shares = 0;
    double balance = 1000.0;
}

public class StockTradingPlatform {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Stock stock = new Stock();
        User user = new User();

        while (true) {
            System.out.println("\n--- Stock Trading Menu ---");
            System.out.println("1. View Stock");
            System.out.println("2. Buy Stock");
            System.out.println("3. Sell Stock");
            System.out.println("4. View Portfolio");
            System.out.println("5. Exit");
            System.out.print("Choose option: ");

            int choice = sc.nextInt();

            switch (choice) {
                case 1:
                    System.out.println("Stock: " + stock.name);
                    System.out.println("Price: " + stock.price);
                    break;

                case 2:
                    System.out.print("Enter shares to buy: ");
                    int buy = sc.nextInt();
                    if (buy * stock.price <= user.balance) {
                        user.shares += buy;
                        user.balance -= buy * stock.price;
                        System.out.println("Stock bought successfully!");
                    } else {
                        System.out.println("Insufficient balance!");
                    }
                    break;

                case 3:
                    System.out.print("Enter shares to sell: ");
                    int sell = sc.nextInt();
                    if (sell <= user.shares) {
                        user.shares -= sell;
                        user.balance += sell * stock.price;
                        System.out.println("Stock sold successfully!");
                    } else {
                        System.out.println("Not enough shares!");
                    }
                    break;

                case 4:
                    System.out.println("Shares Owned: " + user.shares);
                    System.out.println("Balance: " + user.balance);
                    break;

                case 5:
                    System.out.println("Thank you for trading!");
                    sc.close();
                    return;

                default:
                    System.out.println("Invalid choice!");
            }
        }
    }
}
