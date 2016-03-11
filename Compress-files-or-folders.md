### Compressing files or folders

To compress files or folders, you could use as the following example:

    public static void write() throws Exception {
        try {
            FileCompressor fileCompressor = new FileCompressor();
            String[] files = new String[] { "IMG_01.JPG", "/02/IMG_02.JPG", "/03/IMG_03.JPG" };
            for (String file : files) {
                fileCompressor.add(SRC_PATH + file, file);
            }
            fileCompressor.setType(CompressionType.JAR);
            fileCompressor.setLevel(ZipLevel.NORMAL);
            fileCompressor.setCompressedPath("output.jar");
            fileCompressor.compress();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }