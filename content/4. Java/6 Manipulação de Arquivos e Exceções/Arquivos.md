# Lendo arquivo texto com classes File e Scanner
## Classes
- File - Representação abstrata de um arquivo e seu caminho
- Scanner - Leitor de texto
- IOException (Exception)
```java
package application;
import java.io.File;
import java.io.IOException;
import java.util.Scanner;
public class Program {
	public static void main(String[] args) {
		File file = new File("C:\\temp\\in.txt");
		Scanner sc = null;
		try {
			sc = new Scanner(file);
			while (sc.hasNextLine()) {
				System.out.println(sc.nextLine());
			}
		} catch (IOException e) {
			System.out.println("Error: " + e.getMessage());
		} finally {
			if (sc != null) {
				sc.close();
			}
		}
	}
}
```
# FileReader e BufferedReader
## Classes
- FileReader (stream de leitura de caracteres a partir de arquivos)
- BufferedReader (mais rápido)
```java
package application;
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
public class Program {
	public static void main(String[] args) {
		String path = "C:\\temp\\in.txt";
		BufferedReader br = null;
		FileReader fr = null;
		try {
			fr = new FileReader(path);
			br = new BufferedReader(fr);
			String line = br.readLine();
			while (line != null) {
				System.out.println(line);
				line = br.readLine();
			}
		} catch (IOException e) {
			System.out.println("Error: " + e.getMessage());
		} finally {
			try {
				if (br != null)
					br.close();
				if (fr != null)
					fr.close();
			} catch (IOException e) {
				e.printStackTrace();
			}
		}
	}
}
```
# Bloco try-with-resources
- É um bloco try que declara um ou mais recursos, e garante que esses recursos serão fechados ao final do bloco
- Disponível no Java 7 em diante
```java
package application;
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
public class Program {
	public static void main(String[] args) {
		String path = "C:\\temp\\in.txt";
		try (BufferedReader br = new BufferedReader(new FileReader(path))) {
			String line = br.readLine();
			while (line != null) {
				System.out.println(line);
				line = br.readLine();
			}
		} catch (IOException e) {
			System.out.println("Error: " + e.getMessage());
		}
	}
}
```
# FileWriter e BufferedWriter
- FileWriter (stream de escrita de caracteres em de arquivos)  
	• Cria/recria o arquivo: new FileWriter(path)  
	• Acrescenta ao arquivo existente: new FileWriter(path, true)
- BufferedWriter (mais rápido)
```java
package application;
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;
public class Program {
	public static void main(String[] args) {
		String[] lines = new String[] { "Good morning", "Good afternoon", "Good night" };
		String path = "C:\\temp\\out.txt";
		try (BufferedWriter bw = new BufferedWriter(new FileWriter(path))) {
			for (String line : lines) {
				bw.write(line);
				bw.newLine();
			}
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
}
```
# Manipulando pastas com File
```java
package application;
import java.io.File;
import java.util.Scanner;
public class Program {
	public static void main(String[] args) {
		Scanner sc = new Scanner(System.in);
		System.out.println("Enter a folder path: ");
		String strPath = sc.nextLine();
		File path = new File(strPath);
		File[] folders = path.listFiles(File::isDirectory);
		System.out.println("FOLDERS:");
		for (File folder : folders) {
			System.out.println(folder);
		}
		File[] files = path.listFiles(File::isFile);
		System.out.println("FILES:");
		for (File file : files) {
			System.out.println(file);
		}
		boolean success = new File(strPath + "\\subdir").mkdir();
		System.out.println("Directory created successfully: " + success);
		sc.close();
	}
}
```
## Informações do caminho do arquivo
```java
package application;
import java.io.File;
import java.util.Scanner;
public class Program {
	public static void main(String[] args) {
		Scanner sc = new Scanner(System.in);
		System.out.println("Enter a folder path: ");
		String strPath = sc.nextLine();
		File path = new File(strPath);
		System.out.println("getPath: " + path.getPath());
		System.out.println("getParent: " + path.getParent()); // esse pega o diretorio do arquivo
		System.out.println("getName: " + path.getName());
		sc.close();
	}
}
```