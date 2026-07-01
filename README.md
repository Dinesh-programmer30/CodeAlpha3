import java.util.Scanner;

public class AIChatbot {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.println("AI Chatbot Started");
        System.out.println("Type 'bye' to exit.");

        while (true) {
            System.out.print("You: ");
            String input = sc.nextLine().toLowerCase();

            if (input.equals("hello") || input.equals("hi")) {
                System.out.println("Bot: Hello! How can I help you?");
            } else if (input.contains("name")) {
                System.out.println("Bot: I am a Java AI Chatbot.");
            } else if (input.contains("course")) {
                System.out.println("Bot: I can answer simple questions about Java.");
            } else if (input.contains("java")) {
                System.out.println("Bot: Java is an object-oriented programming language.");
            } else if (input.equals("bye")) {
                System.out.println("Bot: Goodbye! Have a nice day.");
                break;
            } else {
                System.out.println("Bot: Sorry, I don't understand your question.");
            }
        }

        sc.close();
    }
}
