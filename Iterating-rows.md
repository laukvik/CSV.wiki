Iterating all rows

    CSV csv = new CSV();
    for (int y=0; y<csv.getRowCount(); y++){
        Row row = csv.getRow(y);
    }
