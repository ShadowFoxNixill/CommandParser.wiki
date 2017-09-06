# CommandParser
An annotation-based command parser built atop the Discord4J library.

# Licensing
This project's license is the GNU LGPL v3, which can be found [here](https://github.com/ShadowFoxNixill/CommandParser/blob/master/LICENSE).

This project implements Discord4J by austinv11, which is covered by the GNU LGPL v3. The source for Discord4J can be found [here](https://github.com/austinv11/discord4j/), and a copy of the LGPL as used in Discord4J is available [here](https://github.com/austinv11/Discord4J/blob/master/LICENSE.txt).

# Using this library
To use this library in your own work:

## Maven
In your repositories section, add the following:
```xml
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
	<repository> <!-- This repo fixes issues with transitive dependencies -->
		<id>jcenter</id>
		<url>http://jcenter.bintray.com</url>
	</repository>
```

In your dependencies section, add the following:
```xml
	<dependency>
		<groupId>com.github.ShadowFoxNixill</groupId>
		<artifactId>CommandParser</artifactId>
		<version>{VER}</version>
	</dependency>
```

`{VER}` can be replaced with:

* A qualified version number, for example `1.0.0`.
* A commit hash, as shown at the top right of the file list.
* `master-SNAPSHOT` for the latest stable version.
* `dev-SNAPSHOT` for the latest development version.

## Gradle
In your repositories section, add the following:
```gradle
maven { url 'https://jitpack.io' }
```

In your dependencies section, add the following:
```gradle
compile 'com.github.ShadowFoxNixill:CommandParser:{VER}'
```

`{VER}` can be replaced with:

* A qualified version number, for example `1.0.0`.
* A commit hash, as shown at the top right of the file list.
* `master-SNAPSHOT` for the latest stable version.
* `dev-SNAPSHOT` for the latest development version.

## Shaded JAR
Using Gradle or Maven is recommended over a shaded jar. However, if for any reason it's not possible, you can download a shaded jar (a single jar that includes all dependencies) from the [releases]() page. Shaded jars are only created for releases and are not available for development snapshots.

# Getting started
To get started with the bot, you'll need to do two or three things:

1. Set up the `CommandReader`.
2. Create `@BotCommand`s.
3. Create `@Deserializer`s and `@Serializer`s, if you want.

## Set up the `CommandReader`
The most efficient setup of the `CommandReader` is using its own `setup` method:

```java
public class BotMain {
  private static CommandReader reader;
  
  public static void main(String[] args) {
    reader = CommandReader.setup(BotMain.class, "insert your token here", true);
  }
  
  // Bot command methods, as explained below, go here
}
```

This one method accomplishes all of the following:

1. Creates a `CommandReader` instance
2. Creates an `IDiscordClient` and logs it in with the supplied token
3. Registers the `CommandReader` as a `MessageReceivedEvent` listener
4. Initiates the default help command system
5. Registers the bot commands from the static methods of the `BotMain` class

# Bot Commands
## Sample bot command
A bot command looks like this:
```java
  @BotCommand(name="echo", usage="!echo <things to echo>")
  public static String echo(IMessage source, @Combine String retVal) {
    return source.getAuthor().mention() + ", you said: " + retVal;
  }
```

* The `@BotCommand` annotation is what tells the CommandReader that it's a command handler.
* The `IMessage` is the incoming message in its entirety. 
* The `String` is the single parameter the command takes.
 * (`@Combine` tells the parser to use the whole string - normally, parameters are space-separated)
* The return value is then sent as a message in the source channel.

And that's it! That's all you have to do to use the command parser - run the `setup` and create `@BotCommand`s.