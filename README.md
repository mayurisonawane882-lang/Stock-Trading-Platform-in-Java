# Stock-Trading-Platform-in-Java
✔ Market Data Display ✔ Buy Stocks ✔ Sell Stocks ✔ Portfolio Management ✔ User Balance Tracking ✔ OOP Concepts (Classes &amp; Objects) ✔ HashMap for Holdings ✔ Menu-Driven Console Interface

import java.util.*;

class Stock {

    String symbol;
    String companyName;
    double price;

    public Stock(String symbol, String companyName, double price) {
        this.symbol = symbol;
        this.companyName = companyName;
        this.price = price;
    }

    public void displayStock() {
        System.out.println(symbol + " | " + companyName + " | Rs." + price);
    }
}

class Portfolio {

    HashMap<String, Integer> holdings = new HashMap<>();

    public void buyStock(String symbol, int quantity) {

        holdings.put(symbol,
                holdings.getOrDefault(symbol, 0) + quantity);

        System.out.println("Stock Purchased Successfully!");
    }

    public void sellStock(String symbol, int quantity) {

        if (holdings.containsKey(symbol)) {

            int currentQty = holdings.get(symbol);

            if (currentQty >= quantity) {

                holdings.put(symbol, currentQty - quantity);

                if (holdings.get(symbol) == 0) {
                    holdings.remove(symbol);
                }

                System.out.println("Stock Sold Successfully!");
            } else {
                System.out.println("Not enough shares available.");
            }
        } else {
            System.out.println("Stock not found in portfolio.");
        }
    }

    public void displayPortfolio() {

        System.out.println("\n----- PORTFOLIO -----");

        if (holdings.isEmpty()) {
            System.out.println("Portfolio is empty.");
            return;
        }

        for (Map.Entry<String, Integer> entry : holdings.entrySet()) {

            System.out.println(
                    entry.getKey() +
                    " : " +
                    entry.getValue() +
                    " shares");
        }
    }
}

class User {

    String name;
    double balance;
    Portfolio portfolio;

    public User(String name, double balance) {

        this.name = name;
        this.balance = balance;
        portfolio = new Portfolio();
    }
}

public class StockTradingPlatform {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        ArrayList<Stock> market = new ArrayList<>();

        market.add(new Stock("TCS", "Tata Consultancy Services", 3500));
        market.add(new Stock("INFY", "Infosys", 1600));
        market.add(new Stock("RELIANCE", "Reliance Industries", 2800));
        market.add(new Stock("HDFC", "HDFC Bank", 1700));

        User user = new User("Mayuri", 100000);

        int choice;

        do {

            System.out.println("\n===== STOCK TRADING PLATFORM =====");
            System.out.println("1. View Market Data");
            System.out.println("2. Buy Stock");
            System.out.println("3. Sell Stock");
            System.out.println("4. View Portfolio");
            System.out.println("5. View Balance");
            System.out.println("6. Exit");

            System.out.print("Enter Choice: ");
            choice = sc.nextInt();

            switch (choice) {

                case 1:

                    System.out.println("\nAvailable Stocks");

                    for (Stock stock : market) {
                        stock.displayStock();
                    }

                    break;

                case 2:

                    System.out.print("Enter Stock Symbol: ");
                    String buySymbol = sc.next();

                    System.out.print("Enter Quantity: ");
                    int buyQty = sc.nextInt();

                    for (Stock stock : market) {

                        if (stock.symbol.equalsIgnoreCase(buySymbol)) {

                            double cost = stock.price * buyQty;

                            if (user.balance >= cost) {

                                user.balance -= cost;

                                user.portfolio.buyStock(
                                        stock.symbol,
                                        buyQty);

                                System.out.println(
                                        "Remaining Balance: Rs."
                                                + user.balance);

                            } else {

                                System.out.println(
                                        "Insufficient Balance");
                            }
                        }
                    }

                    break;

                case 3:

                    System.out.print("Enter Stock Symbol: ");
                    String sellSymbol = sc.next();

                    System.out.print("Enter Quantity: ");
                    int sellQty = sc.nextInt();

                    for (Stock stock : market) {

                        if (stock.symbol.equalsIgnoreCase(sellSymbol)) {

                            user.portfolio.sellStock(
                                    stock.symbol,
                                    sellQty);

                            user.balance +=
                                    stock.price * sellQty;
                        }
                    }

                    break;

                case 4:

                    user.portfolio.displayPortfolio();
                    break;

                case 5:

                    System.out.println(
                            "Current Balance: Rs."
                                    + user.balance);

                    break;

                case 6:

                    System.out.println(
                            "Thank You For Using Platform!");
                    break;

                default:

                    System.out.println("Invalid Choice");
            }

        } while (choice != 6);

        sc.close();
    }
}
