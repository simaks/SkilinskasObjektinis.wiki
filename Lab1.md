## Singleton design pattern

    public class Logger {
        private final static Logger instance = new Logger();
        private SimpleDateFormat sdFormat = new SimpleDateFormat("[yyyy-MM-dd HH:mm:ss]");
    
        private Logger() {
        }
    
        public static Logger getInstance() {
            return instance;
        }
    
        public void logMessage(String message) {
            System.out.println(message);
            message = sdFormat.format(new Date()) + ' ' + message;
            writeData(message);
        }
    
        private void writeData(String message) {
            try {
                FileWriter fw = new FileWriter("game.log", true);
                fw.write(message + "\n");
                fw.close();
            } catch (IOException ioe) {
                System.err.println("IOException: " + ioe.getMessage());
            }
        }
    }

Singleton šablono tikslas yra užtikrinti, kad klasė turėtų tik vieną klasės objektą (angl. instance) bei šio klasės objekto pasiekiamumą globaliu lygiu. Tokiu būdu galima tikėtis greitesnio vykdymo laiko kreipiantis į klasės objektą pakankamai dažnai. Realiuojant Singleton šabloną pati klasė rūpinasi savo klasės objekto sukūrimu ir gyvavimo laiku. 
Nors Singleton šablonas ganėtinai populiarus, yra tam tikrų trūkumų, pvz.: sudėtingas testavimas, priklausomybių slėpimas.