## MainActivity.java
    private void imageUpload(final String imagePath) {

        SimpleMultipartRequest request = new SimpleMultipartRequest(Method.POST, apiUrl, mListener, mErrorListener);
        request.addFile("photo", imagePath);
        request.addMultipartParam("body", "text/plain", "some text");

        RequestQueue mRequestQueue = Volley.newRequestQueue(getApplicationContext());
        mRequestQueue.add(request);
        mRequestQueue.start();

    }
