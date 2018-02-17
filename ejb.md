public class ClienteSmart implements SessionBean {
    private SessionContext ctx = null;
    private Logger logger = Logger.getLogger(ClienteSmart.class);

    public ClienteSmart() {
        super();
    }

    public boolean isClienteSmart(String codEntidad, String codSubentidad, String codUsuario) throws HibernateException {
        boolean isClienteSmart = false;
        if (codEntidad == null || codSubentidad == null || codUsuario == null)
            return false;
        RestTemplate restTemplate = new RestTemplate();
        RequestSmart sol = new RequestSmart();
        sol.setCodiEntiCli(codEntidad);
        sol.setCodiSubeEnt(codSubentidad);
        sol.setCodiUsuaUsr(codUsuario);
        try {
            EJBLocator locator = EJBLocator.getInstance();
            Verificacion verificacion = (Verificacion) locator.getEJBObject(EJBConsts.SB_VERIFICACION);
            String url_activiti = verificacion.obtenerUrlWsRestActivity();
            ResponseSmart respuesta = restTemplate.postForObject(url_activiti + "smart/configurado", sol, ResponseSmart.class);
            if (respuesta.getResultado().equals("1"))
                isClienteSmart = true;
        } catch (Exception e) {
            logger.error("error: ", e);
        }
        return isClienteSmart;
    }

    public void sincronizarValidHistSmart(String idInformeVerificacion) {
        try {
            RestTemplate restTemplate = new RestTemplate();
            EJBLocator locator = EJBLocator.getInstance();
            Verificacion v = (Verificacion) locator.getEJBObject(EJBConsts.SB_VERIFICACION);

            RepositorioCampos rc = (RepositorioCampos) locator.getEJBObject(EJBConsts.SB_REPOSITORIO_CAMPOS);
            EvaluadorReglas er = (EvaluadorReglas) locator.getEJBObject(EJBConsts.SB_EVALUADOR_REGLAS);
            String urlActiviti = v.obtenerUrlWsRestActivity();
            SolicitudVerificacion sv = v.obtenerSolicitudPorInforme(Integer.valueOf(idInformeVerificacion));
            if(isClienteSmart(sv.getCodEntidad(),sv.getCodSubentidad(),sv.getCodUsuario())){
                CampoRegla campoRegla = rc.obtenerCampoReglaByProductoAndNomb(sv.getProducto().getIdProducto(), R_VALID_HIST_SMART);
                String valorRegla = er.obtenerValorRegla(Integer.valueOf(idInformeVerificacion), campoRegla.getIdCampoRegla());
                logger.info("obtener regla de no cloncluyentee");
                CampoRegla campoReglaConcl = rc.obtenerCampoReglaByProductoAndNomb(sv.getProducto().getIdProducto(), R_CONCLUYENTE);
                String valorReglaConcl="";
                if(campoReglaConcl!=null){
                	valorReglaConcl = er.obtenerValorRegla(Integer.valueOf(idInformeVerificacion), campoReglaConcl.getIdCampoRegla());
                	logger.info("valor regla de no cloncluyente:"+valorReglaConcl);
                }
                                
                ActuHistSviSmartInput reqSmt = new ActuHistSviSmartInput();
                reqSmt.setNumeSoliSvi(String.valueOf(sv.getIdSolicitudVerificacion()));
                reqSmt.setResuCampReg(valorRegla);
                reqSmt.setConcluyente(valorReglaConcl);
                
                if(valorRegla==null){
                    logger.warn("No se encontró valor para la regla");
                    return;
                }
                ActuHistSviSmartResponse respuestaValidHistSvi = restTemplate
                        .postForObject(urlActiviti + "smart/actu_valid_hist_smart", reqSmt, ActuHistSviSmartResponse.class);
                logger.debug("respuesta activiti - error: {"+respuestaValidHistSvi.getnErro()+"},mensaje: {"+respuestaValidHistSvi.getError()+"}");
                if(respuestaValidHistSvi.getnErro()==1)
                    throw new Exception("SVISMART devolvió error");
            }
        } catch (Exception e) {
            logger.error("error: ", e);
        }
    }

    @Override
    public void setSessionContext(SessionContext sessionContext) throws EJBException {
        this.ctx = sessionContext;
    }

    @Override
    public void ejbRemove() throws EJBException {

    }

    @Override
    public void ejbActivate() throws EJBException {

    }

    @Override
    public void ejbPassivate() throws EJBException {

    }

    public void ejbCreate() throws CreateException {
        // TODO Auto-generated method stub
    }
}
public interface ClienteSmart extends javax.ejb.EJBLocalObject{
    boolean isClienteSmart(String codEntidad, String codSubentidad, String codUsuario) throws HibernateException;
    void sincronizarValidHistSmart(String idInformeVerificacion);
}

public interface ClienteSmartLocalHome  extends javax.ejb.EJBLocalHome{
    public static final String COMP_NAME="java:comp/env/ejb/ClienteSmartLocal";
    public static final String JNDI_NAME="ejb/svi/ClienteSmart";

    public ClienteSmart create() throws javax.ejb.CreateException;
}
<ejb-jar  xmlns="http://java.sun.com/xml/ns/j2ee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/j2ee http://java.sun.com/xml/ns/j2ee/ejb-jar_2_1.xsd" version="2.1">

   <description><![CDATA[No Description.]]></description>
   <display-name>Generated by XDoclet</display-name>

   <enterprise-beans>

      <!-- Session Beans -->
      <session >
         <description><![CDATA[Description for Verificacion]]></description>
         <display-name>Name for Verificacion</display-name>

         <ejb-name>Verificacion</ejb-name>

         <local-home>com.infocorp.svi.interfaces.VerificacionLocalHome</local-home>
         <local>com.infocorp.svi.interfaces.Verificacion</local>
         <ejb-class>com.infocorp.svi.ejb.Verificacion</ejb-class>
         <session-type>Stateless</session-type>
         <transaction-type>Container</transaction-type>

      </session>
