### Extract compressed file
To compress files or folders, you could use as the following example:

    public static void read() throws Exception {
        try {
            FileCompressor fileCompressor = FileCompressor.read("input.zip");
            fileCompressor.decompress("output/");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
