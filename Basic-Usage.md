
   public static class ClientContextConfig
    {
        public static void AddClientContextConfiguration(this IServiceCollection services, IConfiguration configuration)
        {
            string clientApiUrl = configuration.GetSection("ClientAPI:Url").Value;
            services.AddScoped<ClientContext>(x => ActivatorUtilities.CreateInstance<ClientContext>(
                x, clientApiUrl
                ));
        }
    }

    public static class ClientContextConfig
    {
        public static void AddContextConfiguration(this IServiceCollection services, IConfiguration configuration)
        {
            string clientApiUrl = configuration.GetSection("ClientAPI:Url").Value;
            services.AddScoped<ClientContext>(x => ActivatorUtilities.CreateInstance<ClientContext>(
                x, clientApiUrl
             ));
        }
    }


    public class HealthInsuranceService : IHealthInsuranceService
    {
        private readonly ClientContext _clientContext;
        private string baseRoute = "v1/clinics/healthinsurances/";
        public HealthInsuranceService(ClientContext clientContext)
        {
            _clientContext = clientContext;
        }
        public async Task<RequestResult<HealthInsurance>> Save(HealthInsurance healthInsurance)
        {
            if (healthInsurance.HealthInsuranceId > 0)
                return await _clientContext.PostAsync<HealthInsurance>($"{baseRoute}", healthInsurance);
            return await _clientContext.PutAsync<HealthInsurance>($"{baseRoute}{healthInsurance.HealthInsuranceId}");
        }
        public async Task<RequestResult<bool>> Delete(int id)
        {
            return await _clientContext.DeleteAsync<bool>($"{baseRoute}{id}");
        }

        public async Task<RequestResult<HealthInsurance>> Get(int id)
        {
            return await _clientContext.GetAsync<HealthInsurance>($"{baseRoute}{id}");
        }

        public async Task<RequestResult<List<HealthInsurance>>> GetAll()
        {
            return await _clientContext.GetAsync<List<HealthInsurance>>($"{baseRoute}");
        }
    }


