The PAFS-user application sends data via a message that sends a JSON document to POL.

If a new attribute is added to the PafsCore::Project model that is needed for POL, the [CAMC3 presenter](https://github.com/DEFRA/pafs_core/blob/develop/app/presenters/pafs_core/camc3_presenter.rb#L73) will need to be updated by adding the new attribute to the '''attributes''' method

eg 

'''
def attributes
    fcerm1_mapper.attributes
                 .merge(pf_calculator_presenter.attributes)
                 .merge(funding_sources_mapper.attributes)
                 .merge(
                   {
                     capital_carbon: fcerm1_presenter.carbon_cost_build,
                     carbon_lifecycle: fcerm1_presenter.carbon_cost_operation
                   }
                 )
                 .merge(
                   {
                     confidence: {
                       homes_better_protected: project.confidence_homes_better_protected,
                       homes_by_gateway_four: project.confidence_homes_by_gateway_four,
                       secured_partnership_funding: project.confidence_secured_partnership_funding
                     }
                   }
                 )
                 .merge(
                   {
                     national_grid_reference: project.grid_reference,
                     shapefile: base64_shapefile,
                     urgency_details: fcerm1_presenter.urgency_details,
                     outcome_measures: {
                       om2: households_at_reduced_risk,
                       om2b: moved_from_very_significant_and_significant_to_moderate_or_low,
                       om2c: households_protected_from_loss_in_20_percent_most_deprived,
                       om3: coastal_households_at_reduced_risk,
                       om3b: coastal_households_protected_from_loss_in_next_20_years,
                       om3c: coastal_households_protected_from_loss_in_20_percent_most_deprived,
                       om4a: fcerm1_presenter.hectares_of_net_water_dependent_habitat_created,
                       om4b: fcerm1_presenter.hectares_of_net_water_intertidal_habitat_created,
                       om4c: fcerm1_presenter.kilometres_of_protected_river_improved,
                       om4d: fcerm1_presenter.improve_surface_or_groundwater_amount,
                       om4e: fcerm1_presenter.fish_or_eel_amount,
                       om4f: fcerm1_presenter.improve_river_amount,
                       om4g: fcerm1_presenter.improve_habitat_amount,
                       om4h: fcerm1_presenter.create_habitat_amount
                     },
                     natural_flood_risk_measures: {
                       river_restoration: project.river_restoration,
                       floodplain_restoration: project.floodplain_restoration,
                       leaky_barriers: project.leaky_barriers,
                       offline_flood_storage_areas: project.offline_flood_storage_areas,
                       cross_slope_woodland: project.cross_slope_woodland,
                       catchment_woodland: project.catchment_woodland,
                       riparian_woodland: project.riparian_woodland,
                       floodplain_woodland: project.floodplain_woodland,
                       soil_and_land_management: project.soil_and_land_management,
                       land_and_headwater_drainage_management: project.land_and_headwater_drainage_management,
                       runoff_pathway_management: project.runoff_pathway_management,
                       saltmarsh_mudflats_and_managed_realignment: project.saltmarsh_mudflats_and_managed_realignment,
                       sand_dunes: project.sand_dunes,
                       beach_nourishment: project.beach_nourishment,
                       other_flood_measures: project.other_flood_measures,
                       natural_flood_risk_measures_cost: project.natural_flood_risk_measures_cost]
                     },
                     **new_attribute**: project.new_attribute
                   }
                 )
  end
'''