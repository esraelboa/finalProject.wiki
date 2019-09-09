
getAddressCoordinate method take address from servlet witch user inputted and return marker object with position of realty address  
  public static Marker getAddressCoordinate(String address) throws Exception {
        Marker marker = new Marker();
        Connection c = PostgreSql.getConnection();
        String sql = "select st_x(position) as lng ,st_y(position) as lat,description from realty "
                + "where address =?;";
        PreparedStatement pstmt = c.prepareStatement(sql);
        pstmt.setString(1, address);
        ResultSet rs = pstmt.executeQuery();
        while (rs.next()) {
            marker.setLng(rs.getDouble("lng"));
            marker.setLat(rs.getDouble("lat"));
        }

        return marker;
    }
getAddressDescrption method take address and returns address description     
    public static String getAddressDescrption(String address) throws Exception {
        String description = null;
        Connection c = PostgreSql.getConnection();
        String sql = "select description from realty where address=?";
        PreparedStatement pstmt = c.prepareStatement(sql);
        pstmt.setString(1, address);
        ResultSet rs = pstmt.executeQuery();
        while (rs.next()) {
            description = rs.getString("description");
        }

        return description;
    }
