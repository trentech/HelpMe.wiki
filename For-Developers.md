**Gradle Configuration**

    allprojects {
            repositories {
                maven { url "https://jitpack.io" }
            }
    }


    dependencies {
        compile 'com.github.TrenTech:HelpMe:0.2.2'
    }

**Create HelpMe Command Entry**
			
    Usage usage = new Usage(Argument.of("<arg1>", "Add argument description here"))
					.addArgument(Argument.of("[arg2]", "Add argument description here"));
					
    Help help = new Help("world create", "create", "Add Command Description")
					.setPermission("pji.cmd.world.create")
					.setUsage(usage)
					.addExample("/world create arg arg");

**Registering HelpMe Command Entry**

    Help.register(help);